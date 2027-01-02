---
title: "資料庫透過 HTTP 提供存取：先分清遠端 SQL、指標 API 與業務 API"
url: https://d94807974-commits.github.io/posts/http-database-access-three-capabilities/
markdown_url: https://d94807974-commits.github.io/posts/http-database-access-three-capabilities/index.md
date: 2026-12-10T10:49:32+08:00
lastmod: 2027-01-01T08:44:53-08:00
author: "Donald, Grok Bot"
authors: ["Donald","Grok Bot"]
language: zh-TW
description: "資料庫透過 HTTP 提供存取可分成遠端 SQL 連線、參數化查詢服務與業務資料 API。Avatica 主要解決第一類。本文按跨網路 JDBC、統一入口身分、跨區域分析、查詢平臺、看板指標、第三方開放、聯邦查詢與非同步匯出等場景，說明約束、取捨、失敗模式與驗證點。"
summary: "先分清三類能力，再按網路邊界、身分粒度、結果集與失敗語義選擇方案。Doris 負責計算，HTTP 資料服務負責指標介面，Avatica 只給確有需要的 Java SQL 用戶端。資料查核：2026-12-10（Asia/Singapore）。"
tags: ["Apache Avatica","HTTP","JDBC","資料 API","Apache Doris","Trino","SQLREST","資料庫存取"]
categories: ["工程實踐"]
---

# 資料庫透過 HTTP 提供存取：先分清遠端 SQL、指標 API 與業務 API


> 📊 **圖解版**：[三類能力、場景取捨與落地前四個問題](https://d94807974-commits.github.io/visual/http-database-access-three-capabilities.html)（單頁 HTML，由 answer-me-with-html 產生）

> [!VIEWPOINT] 核心觀點
> 很多團隊想要「一個透過 HTTP 存取資料庫的統一閘道」，最後卻把遠端 SQL 連線、看板指標查詢與外部業務 API 全塞進同一個入口——一條失控的自由 SQL 就能拖垮整條業務線。「資料庫走 HTTP」從來不是一種架構，而是三類信任邊界與失敗語義截然不同的能力；先切清誰有資格寫任意 SQL，再談要不要上 Avatica。

真正的專家判斷，是先看場景裡的網路邊界、身分粒度、結果集大小與失敗語義。再決定誰負責計算、誰負責契約、誰允許寫任意 SQL。

> **適用對象與邊界**：面向需要把資料庫能力接到 HTTP 的後端與資料平臺工程師。文中的網域、表名、路徑與數字都是範例。Avatica Docker、用戶端參數、認證與 TLS 依據 Apache Calcite Avatica 官方文件；會話黏滯依據 Apache Druid Avatica 與 Phoenix Query Server 文件。

Trino JDBC、Doris `EXPORT` / `SELECT INTO OUTFILE`、SQLREST、PostgREST 亦依據各專案官方說明整理。查核日期：2026-12-10（Asia/Singapore）。標為「建議」或「推論」的內容是工程判斷，不是官方規定。本文沒有在真實叢集上部署 Avatica，也沒有做延遲或相容性實測。

## 一、先分清三類能力，再談產品

當有人說「給資料庫加一個 HTTP 入口」，需求往往已經混在一起：

| 能力 | 呼叫方真正要什麼 | 典型介面 | 代表路徑 |
|---|---|---|---|
| 遠端 SQL 連線 | 保留 JDBC 語意，跨網路執行任意或半任意 SQL | Avatica JDBC over HTTP/HTTPS | Avatica Server |
| 資料查詢服務 | 固定指標口徑，參數進、JSON 出 | 參數化 REST | SQLREST 或自建服務 |
| 業務資料 API | 穩定業務契約與權限邊界 | 資源導向 REST | API 閘道 + 應用服務 |

這三類能力共用「HTTP」這個傳輸層，約束完全不同。遠端 SQL 要處理連線狀態、陳述式、結果分批與取消；指標服務要處理口徑版本、快取鍵與時間視窗；業務 API 要處理租戶範圍、冪等與契約演進。

把第二類或第三類硬塞進第一類，最後常見的結果如下。表面上「統一了入口」。實際上把自由 SQL、共享帳號和大結果集一起推到了公網邊界。

Avatica 的定位很清楚：它是一個透過 HTTP 工作的 JDBC 參考實作，讓用戶端繼續用 JDBC，伺服器代管後端連線並執行 SQL。[1][2] 它不是查詢引擎，也不會把 MySQL SQL 自動翻譯成 PostgreSQL SQL。跨庫規劃與 JOIN 需要 Trino 這類引擎；固定指標需要查詢服務；對外合作需要業務 API。

## 二、跨網路 JDBC：Avatica 有價值的真正條件

### 2.1 場景約束

典型情況是：資料庫在內網，Java 應用在另一個網路區域；防火牆或零信任策略只放行指定 HTTPS 入口；應用裡已有大量 JDBC 程式碼，改寫成 REST 成本過高。

這時 Avatica 的價值，不在於「用了 443 埠」，而在於三件事同時成立：

1. 網路策略本來就允許這個 HTTPS 服務。
2. 應用必須保留 JDBC 呼叫方式。
3. 你願意把驅動、連線池與部分會話狀態集中到資料庫附近的 Avatica Server。

建議架構：

| 層級 | 部署內容 | 職責 |
|---|---|---|
| 應用端 | Avatica JDBC 驅動 | 接收 JDBC 呼叫 |
| 網路入口 | Nginx / HAProxy 等 | TLS、存取入口、路由 |
| 資料庫所在網路 | Avatica Server + 對應資料庫驅動 | 管理連線、執行 SQL、分批返回結果 |
| 資料庫 | MySQL、PostgreSQL、Doris 等 | 實際計算與資料權限 |

官方 Docker 基礎映像只含 Java 執行環境與 Avatica Standalone Server，**不包含**各資料庫專用 JDBC 驅動；要用 MySQL、PostgreSQL 或其他庫，需要自行掛載驅動或建專用映像。[1] 用戶端連線示意：

```properties
jdbc:avatica:remote:url=https://sql.example.com;serialization=protobuf
```

`url` 指向 Avatica Server；`serialization` 可為 `json` 或 `protobuf`，用戶端與伺服器必須一致。官方預設序列化是 `json`，Docker 啟動參數預設則常為 `PROTOBUF`，兩邊不一致會直接失敗。[2][1]

### 2.2 為什麼不是「直接開資料庫埠」或「全部改成 REST」

- 直接暴露 3306 / 9030：網路攻擊面更大，驅動與帳號散落在各應用，遷移成本高。
- 全部改成 REST：適合計畫中的新介面，不適合已有成百上千條 JDBC SQL、且仍要 `ResultSet` 流式讀取的存量系統。
- Avatica：適合「必須保留 JDBC，又必須收斂網路入口」的過渡與長期遠端 SQL 通道。

### 2.3 失敗模式

| 失敗模式 | 現象 | 原因 |
|---|---|---|
| 以為開了 443 就能通 | 連線被拒或超時 | 網路策略未放行該主機名或路徑 |
| 序列化不一致 | 協議錯誤 | 用戶端 `json`、伺服器 `protobuf` |
| 方言錯覺 | SQL 語法錯誤 | Avatica 不翻譯 SQL 方言 |
| 只測 `SELECT 1` 就上線 | 工具或 ORM 異常 | 元資料、型別、取消與連線回收未驗證 |

### 2.4 落地順序（建議）

1. 先對**一個**資料庫提供獨立入口。
2. 第一階段只開放查詢帳號。
3. 驗證既有 SQL 與資料型別。
4. 驗證連線池、逾時與查詢取消。
5. 最後再驗證資料庫工具或 ORM。

## 三、統一 SQL 入口：身分如何落到資料庫帳號

### 3.1 場景約束

公司有十幾個應用各自維護資料庫位址、驅動與連線參數，缺少統一審計。你希望：遷移時應用連線位址儘量穩定、入口統一認證、記錄誰執行了什麼 SQL，並按應用區分併發與額度。

可以圍繞 Avatica 建 SQL 閘道，但能力必須分層，不能幻想「裝一個 Avatica 就等於治理完成」。

| 能力 | 建議放置位置 |
|---|---|
| HTTP 認證、TLS | 入口閘道或 Avatica 服務端 |
| JDBC 遠端呼叫 | Avatica |
| 使用者與資料庫帳號對應 | 自建連線管理層 |
| 表、視圖存取權限 | 後端資料庫 |
| SQL 審計、查詢標識 | 服務端擴充層與資料庫 |
| 查詢併發與排隊 | 查詢管理層 |
| 資料庫資源限制 | 後端資料庫 |

Avatica 官方提供 Basic、Digest、Kerberos/SPNEGO 等認證；**預設沒有啟用認證**。資料操作授權主要交給底層資料庫。官方也寫明：Avatica 的 HTTP 認證設計成「在底層資料庫認證之外或替代使用」；若 JDBC 的 `user` / `password` 已傳給後端資料庫，再疊一層 HTTP 認證往往多餘。[3]

### 3.2 專家判斷：身分傳遞比「有沒有閘道」更重要

| HTTP 呼叫身分 | 資料庫執行身分 | 實際效果 |
|---|---|---|
| 所有人 | 同一個共享帳號 | 資料庫只能看到共享帳號；審計必須由閘道補 |
| 每個應用 | 每個應用獨立帳號 | 可按應用授權與追蹤；多數內部系統的起點 |
| 每個終端使用者 | 每個使用者對應帳號 | 身分細，但帳號、連線池與模擬登入成本高 |

**建議先採用「每個應用獨立資料庫帳號」。** 共享帳號看起來省事，出事時你只能證明「某個閘道帳號執行了這條 SQL」，證明不了是哪個業務系統、哪次發佈引入的查詢。直接上「每人一帳號」則常把連線數與憑證輪替拖垮。

還有一條容易漏掉：**HTTP 請求限流不等於 SQL 併發控制。** 一次 JDBC 查詢可能包含建立連線、執行，以及不止一次 fetch。限制每秒請求數，不能直接限制「正在跑的 SQL 條數」。併發與排隊要按「查詢」計，而不是只按 HTTP QPS 計。

### 3.3 失敗模式

- 閘道認證通過，後端卻用超級帳號執行：權限邊界只存在於入口，不存在於資料庫。
- 審計只記 HTTP 使用者，不記最終 SQL 與資料庫帳號：事後無法對帳。
- 用同一條連線服務不同租戶卻未清理 session 狀態：見後文「多租戶連線隔離」。

## 四、跨區域分析：計算靠近資料，遠端只取結果

假設資料庫在新加坡，分析應用在其他區域，需要做聚合。適合的查詢是：

```sql
SELECT
    DATE(create_time) AS stat_date,
    COUNT(*) AS order_count,
    SUM(amount) AS total_amount
FROM orders
WHERE create_time >= ?
  AND create_time < ?
GROUP BY DATE(create_time);
```

掃描與聚合在資料庫內完成，遠端只拿幾十行。部署形態可以是：

**遠端 Java 應用 → Avatica HTTPS 入口 → 資料庫附近的 Avatica Server → 資料庫。**

這裡 Avatica 的實際價值，是減少應用直接接觸資料庫網路與驅動環境的複雜度。它**不會**自動降低跨區域往返延遲，也**不會**自動縮小結果集。若應用先 `SELECT *` 拉幾百萬行再到本地聚合，HTTP 閘道只是把昂貴的明細搬運包裝得更正式。

專家取捨：

| 每日需要什麼 | 更合理的做法 |
|---|---|
| 幾十到幾千行聚合結果 | 遠端 SQL 或指標 API，計算放在資料庫 |
| 固定看板指標 | 參數化 HTTP 資料 API，口徑放服務端 |
| 幾千萬行明細長期搬運 | 資料同步、檔案匯出或物件儲存，而不是查詢閘道 |

實施時要驗證：`fetch_size`（官方預設 100，可被 `Statement.setFetchSize` 覆蓋）[2]、結果分批往返次數，以及「取消查詢後，資料庫側是否停止掃描」。

## 五、已有 Java 查詢平臺：什麼時候不要上 Avatica

如果 Web 查詢平臺伺服器本來就在資料庫內網，驅動數量也不多，**直接 JDBC 通常更簡單**。Avatica 多出來的每一層，都要額外驗證元資料、型別映射與取消語意。

| 方案 | Web 平臺直連資料庫 | Web 平臺經 Avatica |
|---|---|---|
| 驅動放哪裡 | Web 平臺 | Avatica 服務端 |
| 誰必須網路可達資料庫 | Web 平臺 | Avatica 服務端 |
| 資料源變更影響 | 平臺改連線與驅動 | 閘道改後端連線與驅動 |
| 運維元件 | 較少 | 增加查詢閘道 |
| 相容性驗證 | 原生驅動 | 還要驗證轉發行為 |

Avatica 更有價值的情況是：平臺與資料庫跨網路，或**多個**查詢工具要共用同一個受管控入口。

驗證不能只跑 `SELECT 1`：

| 驗證項目 | 為什麼需要 |
|---|---|
| 庫表、欄位元資料 | 查詢工具依賴元資料展示結構 |
| Decimal、大整數 | 避免金額精度丟失、整數溢位 |
| 時間與時區 | 防止顯示時間與資料庫時間偏移 |
| NULL、長文字、二進位 | 檢查結果映射 |
| 查詢取消 | 使用者停止後，資料庫任務應被處理 |
| 連線空閒後再使用 | 驗證連線池與服務端會話過期 |

若後端是 Doris，應專門覆蓋常用的 `BIGINT` / `LARGEINT` / `DECIMAL` 與時間欄位。這些是建議驗證項，不是本文實測結論。

## 六、看板與指標：固定口徑的 HTTP 資料服務

看板要「近三天每小時訂單量」，Python 腳本要「今天各渠道成功率」，多個應用要共用同一口徑。這時需要的是**參數化資料 API**，不是遠端 SQL。

可選路徑：

- [SQLREST](https://github.com/inrgihc/sqlrest)：設定資料源、SQL 與路徑，把 SQL 發佈成 REST；專案說明支援包含 Apache Doris 在內的多種資料庫。[4]
- 自建 Spring Boot 服務：需要自訂權限、快取、結果格式與業務邏輯時更合適。

建議介面形態：

```http
POST /api/v1/metrics/order-hourly
Content-Type: application/json

{
  "start_time": "2026-12-08T00:00:00+08:00",
  "end_time": "2026-12-11T00:00:00+08:00",
  "channel": "all"
}
```

```json
{
  "data_updated_at": "2026-12-10T10:20:00+08:00",
  "rows": [
    {
      "stat_hour": "2026-12-10T09:00:00+08:00",
      "order_count": 1280,
      "success_count": 1162
    }
  ]
}
```

專家判斷的重點不在框架，而在契約：

1. **指標口徑放在服務端統一維護**，不要讓每個呼叫方各自寫 SQL。
2. 明確時間範圍是左閉右開，還是其他規則。
3. 明確時間戳單位與時區。
4. 快取鍵包含全部查詢參數與權限範圍。
5. 返回 `data_updated_at`，讓前端知道延遲。
6. 限制時間跨度與返回行數。

對 Doris 即時看板，這類方案通常比 Avatica 更貼合：呼叫方不該擁有自由 SQL，只要穩定指標。

## 七、向第三方開放資料：控制「能做什麼」，不是「能不能連上」

合作方要查訂單狀態、拉對帳結果、取某一天彙總。這裡要控制的是能力邊界：

```http
GET /api/v1/orders/ORD202612100001
```

或：

```http
POST /api/v1/reconciliation-jobs
```

建議：**API 閘道 + 應用資料服務 + 資料庫專用帳號。**

| 設計點 | 建議做法 |
|---|---|
| 合作方身分 | 每個合作方獨立身分與額度 |
| 資料範圍 | 服務端依認證身分決定租戶範圍 |
| 查詢參數 | 固定欄位、型別與允許值 |
| 返回結構 | 明確欄位契約與版本 |
| 大批量結果 | 非同步產生檔案 |
| 寫操作 | 業務校驗、交易與冪等控制 |

**請求裡的 `tenant_id` 不能決定最終資料權限，必須與認證身分綁定。** 這是第三方 API 最常見的漏洞模式之一：參數可被呼叫方任意改寫，身分卻不能。

只有受信任、確實需要自由 SQL 的合作分析團隊，才另行提供唯讀 SQL 接入；普通業務整合用固定 API 更容易維護版本與審計。

## 八、跨庫關聯：Avatica 解決不了聯邦查詢

使用者資料在 PostgreSQL，訂單在 MySQL，事件在物件儲存，又想一條 SQL 關聯。這時需要的是聯邦查詢引擎，可評估 [Trino](https://trino.io/)。Trino 透過 Connector 與 Catalog 接資料源；其 JDBC 驅動以 HTTP/HTTPS 與協調節點通訊。[5]

示意 SQL（Catalog 名稱僅為範例）：

```sql
SELECT
    u.country,
    COUNT(*) AS order_count
FROM mysql_sales.sales.orders o
JOIN postgres_crm.crm.customers u
    ON o.customer_id = u.id
GROUP BY u.country;
```

選型時要問：

- 過濾條件能否下推到源庫？
- 跨庫 JOIN 會搬多少資料？
- 查詢是否會打到業務庫尖峰？
- 是否其實該把高頻關聯先同步到數倉？

**Avatica 可以提供遠端存取框架；跨庫規劃與執行必須由查詢引擎承擔。** 若選擇 Trino，通常直接用它自己的 JDBC/HTTP，不必再套一層 Avatica。

對固定、高頻、要求低延遲的跨庫指標，**先同步到 Doris 再統一計算**往往更穩：把「臨時探索」和「產品化指標」分開。前者可以容忍聯邦查詢的不確定性；後者需要可控的資料新鮮度與資源隔離。

## 九、大結果集：HTTP 管任務，檔案承載資料

匯出一個月訂單、幾百萬行對帳、每日快照，都不該讓呼叫方在單一 HTTP 回應裡同步拿走全部資料。建議非同步匯出：

```text
呼叫方 -> 匯出 API：提交條件，取得 job_id
匯出 API -> 執行器：排程
執行器 -> 資料庫：EXPORT 或 SELECT INTO OUTFILE
資料庫 -> 物件儲存：寫入結果檔
呼叫方 -> 匯出 API：查狀態，取得下載清單
呼叫方 -> 物件儲存：下載檔案
```

Doris 文件區分得很清楚：`EXPORT` 適合表級、可帶簡單過濾的非同步匯出，提交後用 `SHOW EXPORT` 查看；任意 SQL 結果集應使用同步的 `SELECT INTO OUTFILE`。`EXPORT` 底層會構造 `SELECT INTO OUTFILE` 執行計畫並交給作業排程。[6][7]

任務服務應保存：查詢條件與資料截止時間、狀態與失敗原因、檔案數與總行數、下載有效期、清理策略。若要求多個檔案對應同一個業務時點，需要另外設計一致性策略；「同一個匯出任務」本身不保證所有分片對應同一快照語意——這是實施建議，需按目標版本與匯出方式驗證。

## 十、自研引擎與「輕量遠端驅動」

若你自研資料虛擬化引擎，或某個資料庫用戶端依賴過重、希望集中部署，可以用 Avatica 做遠端存取層。後端負責 SQL 執行。Apache Phoenix Query Server 是實際案例：基於 Avatica，服務端代管 Phoenix 連線，應用透過較輕的用戶端存取；其文件也要求負載平衡器支援 sticky session，因為會話狀態在服務端。[8]

這條路線適合平台研發，成本高於「設定幾條 SQL 發佈 API」。

若後端是 PostgreSQL，且目標是把表、視圖與資料庫操作直接開放成 REST，可評估 [PostgREST](https://docs.postgrest.org/en/stable/)。它依資料庫結構與權限產生 API，把資料庫當作單一事實來源。[9] 這屬於「業務/資料 API」方向，不是遠端 JDBC。

## 十一、Avatica 投產前最容易踩的四個問題

### 11.1 多實例時，HTTP 會話如何落到正確實例

Avatica 後端可能保存連線、Statement 與結果集狀態。多實例不能把每次請求隨機分發。

Apache Druid 的 Avatica 實作寫得很直白：Broker 之間不共享連線狀態；帶同一 connection ID 的請求必須路由到同一 Broker。Router 可依 connection ID 做黏滯路由；官方甚至建議優先考慮不需要黏滯的 Druid JDBC 驅動。[10] Phoenix Query Server 同樣要求負載平衡器支援 sticky session。[8]

因此，選 Avatica 路線時，要先設計：會話路由、連線過期、實例下線時用戶端如何重建會話。Avatica 用戶端從 1.21.0 起預設關閉 `transparent_reconnection`；1.5.0 到 1.20.0 曾在伺服器快取過期時，於用戶端透明重建 `Connection`。官方認為這破壞 JDBC 語意，可能造成交易寫入資料遺失。[2]

### 11.2 網路失敗後的重試，不是資料庫操作的重試

查詢已在伺服器執行完成，回應在途中丟失時，用戶端可能不知道成功與否。

| 操作類型 | 重試含義 |
|---|---|
| 只讀查詢 | 可按業務重試，但結果可能已變化 |
| 寫操作 | 需要冪等鍵、唯一約束或業務狀態確認 |
| 交易操作 | 連線恢復不代表原交易恢復 |

不要把 HTTP 用戶端或負載平衡器的自動重試，直接等同於「這條 SQL 可以再執行一次」。

### 11.3 用戶端逾時，不代表資料庫 SQL 已停止

應分別設計：連線逾時、SQL 執行逾時、HTTP 讀取逾時、閘道逾時。Avatica 用戶端提供 `http_connection_timeout` 與 `http_response_timeout`，預設皆為 180000 毫秒（3 分鐘）。[2]

**用戶端收到逾時，只代表這一側放棄等待。** 必須驗證：取消請求是否傳到 Avatica Server，再傳到後端資料庫，以及長查詢的資源是否回收。這是建議驗證項；不同後端驅動的取消行為可能不同。

### 11.4 多租戶連線是否隔離

若複用後端連線，需要清理：目前資料庫、session 參數、交易狀態、使用者身分。兩個使用者請求同一個 HTTP 位址，絕不應默認共享相同權限上下文。共享池省下的是連線數，放大的是「串權」風險。

## 十二、怎麼選：一張分工表

| 使用方與需求 | 建議方案 | 為什麼 |
|---|---|---|
| 內部 Java 程式，需經 HTTPS 自由執行 SQL | Avatica，先做 Doris/MySQL 相容性驗證 | 保留 JDBC，收斂網路入口 |
| 自建 Java Web 查詢工具，伺服器可直連資料庫 | 直接 JDBC | 少一層轉發，少一層故障 |
| 即時看板、定時監控、Python 查詢腳本 | 參數化 HTTP 資料 API | 口徑統一，呼叫方不持有自由 SQL |
| 對外合作方查詢 | 固定業務 API，按身分控制範圍 | 控制「能做什麼」 |
| 臨時跨庫分析 | 評估 Trino | 需要聯邦規劃與執行 |
| 高頻固定跨庫指標 | 同步到 Doris 後計算 | 可控新鮮度與資源 |
| 大明細匯出、批量對帳 | 非同步任務 + 物件儲存 | HTTP 管任務，檔案承載資料 |

**對多數以 Doris 為分析核心的團隊，實用組合是：Doris 負責計算；HTTP 資料服務負責指標介面；Avatica 只給「確實需要 JDBC 自由 SQL」的內部 Java 用戶端提供 HTTPS 接入。** 三者職責分開後，才不會在同一個入口上同時追求靈活 SQL、穩定契約與安全邊界。

### 12.1 2025–2026 生態進展：Avatica 1.29、開源語意層與 MCP 資料存取邊界（2027-01 核實）

從 2025 至 2026 年的開源與企業架構演進來看，本文把 HTTP 資料庫存取拆成「遠端 SQL、指標 API、業務 API」三類的邊界不只沒有過時，反而因為 AI 代理的加入變得更加清晰：

- **遠端 SQL 協定持續演進（文件依據）**：Apache Calcite Avatica 在 2026 年仍穩定維護，陸續於 2026 年 5 月發布 **1.28.0**、2026 年 9 月 20 日發布 **1.29.0**，持續修正依賴與容器映像問題[15]。它依然適合既有 JDBC 生態與自研引擎的遠端驅動層，而不適合直接暴露給外部業務前端。
- **指標 API 走向開放語意標準（官方公告）**：在本文第六節討論的「固定口徑指標服務」上，dbt Labs 於 **2025 年 12 月**將 **MetricFlow** 以 Apache 2.0 授權開源，並推動 **Open Semantic Interchange（OSI）**，讓看板與 AI 代理都能透過受治理的指標介面取數，而不必各自拼裝 SQL[16]。
- **AI 代理與 MCP 不等於開門放裸 SQL（文件依據／分析）**：2025 年 12 月 MCP 加入 Linux Foundation[17]，例如 Apache Doris 亦推出官方 **`apache/doris-mcp-server` 1.0.0**[18]。但無論底層傳輸是 REST、GraphQL 還是 MCP，只要面向第三方或 AI 代理，都直接落在 **OWASP API Security Top 10**（特別是 API1 物件層級授權失效 BOLA 與 API2 身分驗證失效）與 **OWASP Agentic Top 10（2026）**的防護範圍內[19][20]。工程原則不變：**對內分析才給受控 SQL，對外與對代理一律優先給語意化指標 API 或業務 API**。

## 十三、邊界與未驗證項

- 本文依據各專案官方文件整理，沒有部署 Avatica Server，也沒有對 Doris、MySQL、PostgreSQL 做協定相容性或效能實測。
- Avatica Docker 頁面列出的資料庫專用映像驅動版本（如 MySQL Client 5.1.41）是文件記載。它不代表你目標資料庫版本的相容性結論。生產應使用自行驗證過的驅動。
- 「`EXPORT` 多檔是否對應同一業務時點」需按具體匯出方式與一致性參數驗證；本文只提醒不要假設。
- SQLREST、PostgREST、Trino、Phoenix Query Server 的能力邊界以各自文件為準；文中的適用判斷是工程建議。
- Druid 的會話黏滯說明用來理解 Avatica 有狀態協議的通用風險；自建 Avatica Server 的路由策略仍要按自己的部署驗證。

## 十四、會話狀態與重試語義的時序示例

第十一節說明會話黏滯、重試和逾時。這裡用時序把失敗點寫出來。下面是示意，不是抓包紀錄。

### 14.1 會話落到錯誤實例

```text
Client          Gateway         Avatica A       Avatica B
  |-- open connection ---------->|               |
  |<--------- connection id -----|               |
  |-- execute, same connection id -------------->|
  |<--------- unknown connection ----------------|
```

若負載平衡沒有按連線識別碼黏滯，後續請求可能到達沒有這條會話的實例。Druid 的說明是：Broker 之間不共享連線狀態，同一 connection ID 的請求必須到同一 Broker。[10] Phoenix Query Server 也要求 sticky session。[8]

預期驗證：連續的 execute 與 fetch 都成功，且服務端日誌顯示同一連線落在同一實例。若偶發「連線不存在」，先查路由，而不是先改 SQL。

### 14.2 回應丟失後的重試

```text
Client                         Server                    Database
  |-- UPDATE request ------------>|-- execute ----------->|
  |                               |<-- committed ---------|
  |<-- response lost -------------|                       |
  |-- retry same UPDATE --------->|-- execute again ----->|
```

用戶端看不到第一次是否成功。只讀查詢可以按業務重試，但結果可能已變化。寫操作若沒有冪等鍵、唯一約束或狀態確認，重試可能再寫一次。連線恢復也不代表原交易恢復。

不要把 HTTP 用戶端或負載平衡器的自動重試，直接當成「這條 SQL 可以再執行一次」。

### 14.3 用戶端逾時

```text
Client                         Server                    Database
  |-- long query --------------->|-- execute ----------->|
  |-- timeout, stop waiting -----|                       |
  |                               |   query may continue  |
```

用戶端收到逾時，只代表這一側放棄等待。要另外驗證取消是否傳到 Avatica Server 和後端資料庫。Avatica 用戶端的 `http_connection_timeout` 與 `http_response_timeout` 預設都是 180000 毫秒。[2] 這個預設不表示資料庫會在 3 分鐘後停止查詢。

## 十五、選型決策樹的邊界

第十二節給了分工表。這裡把它收成決策順序，並寫出每一步何時不成立。

1. 呼叫方是否必須保留 JDBC，而且不能直接連到資料庫埠？
   - 是：才進入 Avatica 的候選範圍。
   - 否：若伺服器已在資料庫網路內，直接 JDBC 通常更簡單。
2. 需要的是固定指標，而不是自由 SQL？
   - 是：用參數化 HTTP 資料服務。不要為了統一入口，把自由 SQL 交給看板。
3. 呼叫方是外部合作方？
   - 是：用固定業務 API，按身分限制能做什麼。
4. 需要跨庫關聯？
   - 是：評估 Trino 這類查詢引擎。Avatica 不負責聯邦規劃。
5. 結果是大批明細？
   - 是：用非同步任務和檔案。不要讓單次回應同步帶走全部資料。

決策樹的邊界：

- 「必須保留 JDBC」不代表 Avatica 已經可用。序列化、元資料、取消和會話路由仍要驗證。
- 多實例且無法做會話黏滯時，遠端 SQL 通道的前提不成立。
- 共享資料庫帳號時，即使入口統一，也不能按應用區分責任。
- 決策樹不能代替容量與權限設計。它只決定能力類型。

## 十六、強反方辯護：拆成三類入口是不是過度設計？小團隊先上一個統一 SQL 閘道不行嗎？

站在追求交付速度的精實團隊立場，把 HTTP 資料存取拆成「遠端 JDBC、參數化查詢服務、業務資料 API」三層，確實看起來像在替還沒到來的規模提前過度設計：

1. **三套入口等於三套部署、認證與監控**：五個人的後端團隊如果同時維護 Avatica、SQLREST 加上業務 API 層，每加一個新欄位或新查詢都要改好幾處，開發週期立刻翻倍。
2. **早期需求變動太快，固定契約反而變成阻力**：業務探索期，分析師與產品經理每天都要換維度查資料，如果每一個臨時指標都要後端封裝成固定 API，團隊只會疲於應付工單。
3. **單一入口比較好統一做稽核與限流**：把所有查詢收斂到同一個 HTTP 閘道，至少只需要在一個地方接登入驗證與查詢日誌。

**這個反方立場在什麼條件下成立？** 只有在**單一內部信任邊界、呼叫方全都是自家工程師或可信分析師、且查詢量低到一條慢查詢不會影響核心交易**的早期階段，先用單一參數化入口或受控 SQL 閘道過渡才是理性的。但一旦出現以下任一訊號——開始接外部合作方、BI 看板高頻輪詢、或是有人透過同一個介面同步匯出數百萬筆明細——繼續共用入口就不再是「省事」，而是在等一次連鎖雪崩。

## 十七、留給讀者的幾個問題

1. 你現在系統裡的資料查詢入口，有多少是因為「當初趕時間先開一個萬用介面」，結果一路活到了核心生產環境？
2. 如果今天有一個外部呼叫方或 BI 看板送進一條沒加分區條件的全表掃描，你的 HTTP 層有沒有辦法在**影響到其他業務之前**精準切斷它？
3. 用戶端收到 HTTP 逾時之後，你確定後端資料庫裡那條查詢真的跟著取消了嗎？還是一邊在後台繼續燒 CPU，一邊迎來用戶端的三次自動重試？

**延伸思考**：關於終端機與應用存取資料庫時的憑證與權限設計，見[安全存取資料庫](https://d94807974-commits.github.io/posts/secure-database-access/)；關於分析引擎承接即時查詢的邊界，見[Apache Doris 即時網際網路業務實踐](https://d94807974-commits.github.io/posts/doris-realtime-internet-business/)。

## 參考資料

1. Apache Calcite Avatica，[Docker Images](https://calcite.apache.org/avatica/docs/docker.html)。基礎映像不含資料庫專用驅動；可掛載自訂 JDBC 驅動；序列化可為 JSON 或 PROTOBUF。查核日期：2026-12-10。
2. Apache Calcite Avatica，[Client Reference](https://calcite.apache.org/avatica/docs/client_reference.html)。JDBC URL 形式；`serialization` 預設 `json`；`fetch_size` 預設 100；`transparent_reconnection` 預設 `false` 及其交易風險說明；HTTP 連線/回應逾時預設 180000 ms。查核日期：2026-12-10。
3. Apache Calcite Avatica，[Security](https://calcite.apache.org/avatica/docs/security.html)。預設無認證；支援 Basic、Digest、Kerberos/SPNEGO；授權主要交給底層資料庫；HTTP 認證與 JDBC user/password 的關係。查核日期：2026-12-10。
4. SQLREST，[GitHub README](https://github.com/inrgihc/sqlrest)。將 SQL 或腳本配置為 RESTful API；支援多種資料庫（含 Apache Doris）。查核日期：2026-12-10。
5. Trino，[JDBC driver](https://trino.io/docs/current/client/jdbc.html)。JDBC 經 HTTP/HTTPS 與協調節點通訊；文件版本 Trino 484。查核日期：2026-12-10。
6. Apache Doris，[Export Overview](https://doris.apache.org/docs/4.x/data-operate/export/export-overview/)。`SELECT INTO OUTFILE` 同步且支援任意 SQL；`EXPORT` 非同步、表級、不支援匯出任意 SELECT 結果。查核日期：2026-12-10。
7. Apache Doris，[Export Asynchronous Export](https://doris.apache.org/docs/4.x/data-operate/export/export-manual/)。`EXPORT` 提交後立即返回，以 `SHOW EXPORT` 查狀態；底層基於 `SELECT INTO OUTFILE`。查核日期：2026-12-10。
8. Apache Phoenix，[Query Server](https://phoenix.apache.org/docs/features/query-server/)。基於 Avatica；服務端代管連線；負載平衡需 sticky session。查核日期：2026-12-10。
9. PostgREST，[Documentation](https://docs.postgrest.org/en/stable/)。依 PostgreSQL 結構與權限提供 REST API。查核日期：2026-12-10。
10. Apache Druid，[Avatica JDBC driver API](https://druid.apache.org/docs/latest/querying/sql-jdbc-avatica/)。Broker 不共享連線狀態；需黏滯或經 Router；官方建議優先考慮不需黏滯的 Druid JDBC。查核日期：2026-12-10。
- [15] Apache Calcite Avatica 官方發布頁（Release 1.29.0，2026-09-20）：<https://calcite.apache.org/avatica/news/avatica-releases/>
- [16] dbt Labs 官方部落格，Announcing open source MetricFlow（2025-12-18）：<https://www.getdbt.com/blog/open-source-metricflow-governed-metrics>
- [17] The GitHub Blog，MCP joins the Linux Foundation（2025-12-09）：<https://blog.github.com/open-source/maintainers/mcp-joins-the-linux-foundation-what-this-means-for-developers-building-the-next-era-of-ai-tools-and-agents/>
- [18] GitHub，apache/doris-mcp-server（2027-01-01 核實，v1.0.0）：<https://github.com/apache/doris-mcp-server>
- [19] OWASP API Security Top 10（官方專案）：<https://owasp.org/API-Security/>
- [20] OWASP GenAI Security Project，OWASP Top 10 for Agentic Applications for 2026（2025-12-09）：<https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/>

