---
title: "哪些網際網路業務適合用 Apache Doris 做即時計算？先看資料形態、查詢形態與延遲語義"
url: https://d94807974-commits.github.io/posts/doris-realtime-internet-business/
markdown_url: https://d94807974-commits.github.io/posts/doris-realtime-internet-business/index.md
date: 2026-12-10T00:48:00+08:00
lastmod: 2027-01-01T08:42:25-08:00
author: "Donald, Grok Bot"
authors: ["Donald","Grok Bot"]
language: zh-TW
description: "判斷網際網路業務適不適合把即時計算放在 Apache Doris，不看它是否號稱即時，而看資料形態、查詢形態與延遲語義。本文用電商、廣告、內容、遊戲、配送、SaaS 與可觀測性場景，說明 Doris 適合承擔的分析、不該承擔的交易與觸發動作，並拆開寫入提交、查詢可見與彙總刷新三個時間點。依據官方文件整理，範例 SQL 未在叢集執行。"
summary: "從大促十分鐘的支付成功率下降出發，把「即時」拆成四種需求與三個時間點，提出三軸判斷框架，再按狀態與事件的關係重組七個場景，補充 Sequence 欄、分區鍵、物化視圖刷新、Routine Load 與 Label 的去重邊界。資料查核：2026-12-10（Asia/Singapore）。"
tags: ["Apache Doris","即時計算","即時分析","資料建模","Unique Key","物化視圖","指標口徑","OLAP"]
categories: ["工程實踐"]
---

# 哪些網際網路業務適合用 Apache Doris 做即時計算？先看資料形態、查詢形態與延遲語義


> 📊 **圖解版**：[判斷框架、資料形態與即時性分層](https://d94807974-commits.github.io/visual/doris-realtime-internet-business.html)（單頁 HTML，由 answer-me-with-html 產生）

> [!VIEWPOINT] 核心觀點
> 許多團隊把 Apache Doris 引進來之後，第一反應是「既然查詢這麼快，乾脆把交易點查與即時看板全塞進去」——結果一邊拖慢分析，一邊在延遲口徑上跟業務吵個沒完。判斷業務該不該用 Doris，關鍵不在跑分有多高，而在分清三個常被混在一起的時間點：「已寫入」「查詢可見」與「彙總已刷新」，並誠實劃出交易系統與分析引擎的邊界。

按主鍵點查、一次請求扣款鎖庫存的交易路徑，以及定時補償動作，應交給交易系統或計時執行系統。另外，「已寫入」「查詢可見」「彙總已刷新」是三個不同的時間點，驗收時要分開量。

> **適用對象與邊界**：面向評估用 Apache Doris 做電商、廣告、內容、遊戲、配送、SaaS 與可觀測性分析的工程師。文中的表名、欄位與數字都是範例。本文技術細節依據 Apache Doris 4.x 與 3.x 官方文件整理。範圍包含 Unique Key、Sequence 欄、匯入可見性、Group Commit、Routine Load、物化視圖、Bitmap、倒排索引與 Workload Group。查核日期 2026-12-10（Asia/Singapore）。

> 標為「建議」或「推論」的內容是工程判斷，不是官方規定。本文的範例 SQL 沒有在任何叢集上執行，也沒有做效能實測。

## 一、先拆開「即時」：四種需求，三個時間點

大促開始十分鐘，訂單量上漲，支付成功率卻下降了。營運想知道哪些商品受影響，支付團隊想確認問題是否集中在某個渠道，研發想看看是否只出現在新版本。三組人面對同一個異常，需要按不同維度分析，並隨時從彙總數字追到訂單明細。

這類問題適合 Doris。但「即時」這個詞會掩蓋差異。業務說的即時，至少有四種：

| 需求 | 業務問題 | 常見實作 |
|---|---|---|
| 即時入庫 | 剛支付的訂單多久能查到？ | CDC、訊息佇列、持續匯入 |
| 即時查詢 | 過去 15 分鐘各渠道的支付情況如何？ | 在最新可見的資料上執行 SQL |
| 持續維護指標 | 每批資料到達後，如何更新受影響的統計結果？ | 彙總表、物化視圖、排程或串流處理 |
| 事件觸發動作 | 某筆訂單逾時後，如何立即觸發補償？ | 計時器、串流處理或業務服務 |

Doris 最適合前兩種。第三種要看指標能否合併、刷新範圍多大、允許多少延遲。第四種需要執行系統維護狀態、管理重試，並保證動作冪等。

還有一層容易被忽略：同一條資料從寫入到被看板看到，中間至少經過三個時間點。

1. **寫入提交。** Doris 把每次匯入當作一個交易。交易依序經過 `PREPARE`、`PRECOMMITTED`、`COMMITTED`，最後進入 `VISIBLE`；失敗則變成 `ABORTED`，資料被丟棄。文件明確寫道，資料在 `COMMITTED` 時已經在磁碟上，但還不能讀取；要等背景程式把 `PublishVersion` 送到每個受影響 tablet 的所有副本並得到確認，交易才進入 `VISIBLE`。[1]
2. **查詢可見。** 只有 `VISIBLE` 之後開始的查詢才看得到新資料。Doris 目前只支援 READ COMMITTED 隔離級別，單條語句在開始時取得所涉及表的快照。[2]
3. **彙總刷新。** 如果看板讀的是非同步物化視圖，還要再加上一次刷新。官方說明非同步物化視圖與基礎表最終一致，不能即時同步，也不保證即時一致。[3]

所以「匯入成功」不等於「查得到」，「查得到明細」也不等於「彙總已經更新」。

Group Commit 會把這件事放大。它把高併發的小批次寫入合併成一個交易。`sync_mode` 下請求會等到合併後的交易可見才返回；`async_mode` 下資料先寫入接收它的 BE 本機 WAL，請求立即返回，合併交易稍後才提交。兩個觸發條件是 `group_commit_interval_ms`（預設 10 秒）和 `group_commit_data_bytes`（預設 128 MB），先到者觸發。[4] 如果即時看板對新鮮度要求以秒計，就要確認寫入端用的是哪一種模式。

## 二、判斷框架：資料形態、查詢形態、延遲語義

選型時，把業務問題放到三個軸上看。

| 軸 | 要問的問題 | 偏向 Doris | 偏向其他系統 |
|---|---|---|---|
| 資料形態 | 一行代表最新狀態、一次事件，還是一個彙總值？ | 狀態與事件並存，需要互相比對 | 只有單一實體的最新狀態 |
| 查詢形態 | 是否要掃描大量記錄、關聯多個實體、頻繁換維度、回查明細？ | 多維分析加下鑽 | 按主鍵取一列 |
| 延遲語義 | 要的是「查到最新可見資料」，還是「到點執行動作」？ | 前者 | 後者 |

把三個軸合起來，可以得到一張適用性判斷表：

| 業務問題 | 是否適合放在 Doris | 理由 |
|---|---|---|
| 過去 15 分鐘各渠道、各版本的支付成功率，並下鑽到訂單 | 適合 | 多維掃描、關聯、下鑽，讀最新可見資料 |
| 各區域目前積壓的待接單訂單，以及卡在哪個節點 | 適合 | 狀態表加節點事件 |
| 依 trace 找到失敗請求，再統計受影響的交易 | 適合 | 日誌檢索加業務彙總 |
| 結帳時按主鍵讀取一筆訂單並鎖定庫存 | 不適合 | 一次請求內的交易路徑 |
| 訂單到達接單截止時間時，立即發放補償 | 不適合 | 沒有新事件，需要計時器觸發 |
| 推薦服務線上召回時讀取使用者特徵 | 通常不適合 | 請求鏈路的延遲預算與點查負載 |

點查需要多說一句。Doris 提供高併發主鍵點查能力：在 Unique Key 的 Merge-on-Write 表上使用行存，並走 SHORT-CIRCUIT 查詢路徑。[5] 但文件也指出，Doris 預設的列式儲存與查詢規劃路徑並不適合這種類 KV 的請求。[5] 因此，點查可以作為分析系統的附帶能力，不應成為把交易鏈路搬進 Doris 的理由。

交易也要分清。Doris 支援顯式交易（`BEGIN` 到 `COMMIT`），但顯式交易內不支援查詢與 DDL，隔離級別只有 READ COMMITTED。[2] 這與「一次請求內完成扣款、庫存鎖定與提交，並對同一列做併發控制」的線上交易要求不是同一件事。

## 三、資料形態：狀態、事件、彙總

### 3.1 狀態表與事件明細回答不同的問題

電商大促期間，營運常同時問：

- 目前有多少訂單待支付、待發貨？積壓集中在哪些店鋪？
- 最近 15 分鐘哪個支付渠道失敗更多？影響了哪些裝置和用戶端版本？
- 成交額增長來自支付訂單數，還是客單價？

這些問題通常需要兩張粒度不同的事實表：

| 資料表 | 一行代表什麼 | 能回答的問題 |
|---|---|---|
| 訂單目前狀態表 | 一個訂單的最新狀態 | 目前有多少待支付、待發貨訂單？ |
| 業務事件明細表 | 一次支付、退款或狀態變化 | 某小時發生過幾次支付成功或退款？ |

一筆訂單支付後又退款，目前狀態表裡它是「已退款」，事件明細裡仍然有一條成功支付和一條退款。只保留目前狀態，歷史過程會丟失；只保留事件，每次查訂單現狀都要從歷史事件推導。

### 3.2 三種表模型，對應三種資料形態

| 資料形態 | 優先評估的模型 | 官方描述的特性 | 設計重點 |
|---|---|---|---|
| 瀏覽、點擊、日誌這類追加明細 | Duplicate Key | 預設模型，保留所有原始記錄；兩列完全相同也都會保留[6] | 業務去重要另外設計 |
| 訂單、使用者、商品這類最新狀態 | Unique Key | 每個主鍵只保留一列，2.1 起預設使用 Merge-on-Write，在寫入時解決重複[7] | 保證主鍵穩定，處理更新順序和刪除 |
| 穩定維度上的可合併指標 | Aggregate Key 或顯式彙總表 | 在匯入與背景合併階段預聚合，查詢時再按聚合鍵做最終聚合[8] | 定義哪些指標能相加、合併和修正 |

Duplicate Key 不做去重，這對明細是優點，也是風險：上游重複投遞的事件會原樣留下兩列。後面第六節會再談。

### 3.3 Unique Key 的順序問題：MVCC 版本與 Sequence 欄

**現象**：訂單狀態先變成「已支付」，再變成「已發貨」。因為網路延遲或併發消費，「已支付」反而晚到，把「已發貨」覆蓋掉。

**原因**：Unique Key 表重複匯入相同主鍵時，Doris 依匯入版本號決定覆蓋順序。高版本覆蓋低版本。[9] 版本號反映寫入 Doris 順序，不是源端發生順序。官方也指出，同一主鍵的資料在同一批次或跨批次匯入時，替換順序沒有保證，最終結果不確定。[9]

**做法**：在建表時用 `function_column.sequence_col` 指定一個 Sequence 欄，例如源端遞增的版本號。相同 Key 的列中，Sequence 值較大的勝出。[7][9] Sequence 欄只支援 Unique 模型，型別只能是整數、`DATE` 或 `DATETIME`。[9] 要注意兩點：

- 如果兩列的 Sequence 值相等，會退回到按載入順序決定。[7] 只精確到秒的更新時間可能出現並列，需要另外定義如何處理。
- 官方提醒，Unique Key 表預設不允許多個 `UPDATE` 在同表併發執行。行級更新會覆寫其他 Value 欄，同時改同一列行為未定義。[9] 即時狀態同步應以匯入為主，不要把頻繁的 SQL `UPDATE` 當作更新路徑。

### 3.4 分區鍵必須是 Unique Key 的子集

若訂單狀態表按建立日期分區，分區欄必須是 Unique Key 子集。否則同一 Key 可能落到兩個分區，去重失效。[7] 這帶來兩個設計後果：

- 主鍵至少要包含訂單識別與建立日期。
- 後續的狀態更新必須繼續攜帶原始建立日期，寫回對應分區。如果改用會變化的更新時間做分區鍵，同一個業務訂單就可能出現在不同分區。

## 四、場景：適合承擔什麼，不該承擔什麼

這一節不逐一介紹產品，而是按「狀態與事件的關係」把七個場景歸成三組。

### 4.1 狀態與過程並存：電商支付、遊戲虛擬經濟、配送履約

**電商支付。** 難點是業務時間與金額粒度。「今天支付金額」按支付發生時間統計，「今天建立訂單的已支付金額」屬於訂單建立批次。退款記在退款發生日，還是回沖原支付日，也會改變報表。建議把這些口徑分別命名；查詢時先把商品、支付、退款分別聚合到目標粒度，再做關聯，避免一對多 JOIN 把金額乘大。

**遊戲虛擬經濟。** 某伺服器金幣總量突然增加，目前餘額只能說明系統裡有多少金幣。要定位原因，需要知道金幣來自哪個活動、任務、補償或商品。可以設計兩類資料：

- 餘額快照，用於查某個時點的帳戶餘額。
- 貨幣流水，記錄每次產出、消耗、調整與補償，保留業務流水 ID、角色、伺服器、發生時間與來源。

同一個統計範圍內，可以用「期初餘額 ＋ 期間產出 − 期間消耗 ＋ 淨調整」核對期末餘額。出現差異時，再檢查漏採、重複入庫、跨日遲到與調整規則。同一筆補償被重複投遞時，流水唯一標識比過濾重複金額可靠。

**配送履約。** 即時配送訂單經過商家接單、備貨、取貨、配送、簽收這些節點。Doris 可以用目前狀態計算區域積壓，再用節點事件計算各階段耗時。

這裡有一個很典型的時間問題：**訂單即使沒有產生新事件，也會隨著時間流逝，從待接單變成接單逾時。** 如果只是查目前逾時量，可以在 SQL 中比較目前時間與接單截止時間。如果每個訂單到截止點就要觸發補償，則需要帶計時器的執行系統負責觸發並記錄處理結果。只監聽 CDC 更新，無法覆蓋沒有新事件的逾時訂單。

這三個場景的共同點是：Doris 負責「看見」與「分析」，不負責「執行」。

### 4.2 跨來源拼接人群：廣告增長、內容推薦、SaaS 用量

**廣告與增長。** 廣告後臺能看到曝光與點擊，產品埋點能看到啟用，交易系統能看到付費。增長團隊想把這些環節串起來。歸因規則較簡單時，可以用 SQL 處理；涉及跨裝置身分解析、多觸點歸因或複雜回補規則時，建議由上游生成歸因結果，再交給 Doris 做多維分析。

最容易算錯的是分子與分母屬於不同人群。假設今天有 1 萬個新註冊使用者和 2 千個付費使用者，付費使用者可能主要來自上週註冊的人。要計算今天註冊使用者的 7 日首購率，需要先固定今天的註冊人群，再觀察其中多少人在註冊後 7 日內首購。觀察期尚未結束的批次，應標明目前成熟度。

去重人數也有類似陷阱。兩個小時各有 100 個活躍使用者，合併時需要先求使用者集合的聯集。選擇取決於精度要求：

| 方式 | 精度 | 官方說明 |
|---|---|---|
| 直接 `COUNT(DISTINCT ...)` | 精確 | 查詢時計算 |
| Bitmap | 精確（整數 ID） | 可在 Aggregate、Unique、Duplicate 表中作為非 Key 欄；在 Aggregate 表中聚合型別為 `BITMAP_UNION`[10] |
| Bitmap 加 `bitmap_hash()` | 約千分之一誤差 | 即時場景若不使用全域字典，`bitmap_hash()` 可能造成約千分之一的誤差；不能容忍時可用 `bitmap_hash64`[10] |
| HLL | 約 1%–2% 誤差 | 以很低的空間與時間開銷計算基數[11] |

歷史事件被撤銷或使用者身分對應被糾正時，已經合併的集合可能需要從明細重算。這是建議：需要撤銷的指標，不要只保留合併後的集合。

**內容與短影片。** 單看點擊率上漲，很難判斷策略是否改善了體驗。點擊增加的同時，有效播放率可能下降。這裡有兩個值得提前確定的口徑：

1. **指標粒度。** 點擊次數除以曝光次數衡量事件轉化。點擊人數除以曝光人數衡量使用者轉化。
2. **維度的時間語義。** 一條內容從 A 類改到 B 類後，使用目前分類關聯，就會把歷史播放歸到 B 類。需要複盤發布當時的效果時，應使用事件快照或帶有效期的歷史維表。

推薦策略的監測、實驗指標與歷史複盤可以由 Doris 承擔。線上召回、排序與特徵讀取則按請求鏈路的延遲預算設計。

**SaaS 與訂閱。** 用量統計可以分為營運估算、待結算用量與最終帳單。營運看板允許近期資料持續修正；待結算用量需要統一去重和遲到規則；最終帳單需要記錄結算截止點、使用的規則版本與後續調整流水。這樣才能解釋「今天看板顯示的用量」和「上月發票上的用量」為什麼有差異。

多租戶場景還要分別考慮資料授權與資源管理。可以評估用 Workload Group 管理查詢資源。4.x 文件把 Workload Group 定義為 Doris 程序內的邏輯資源隔離，可對 CPU、記憶體與 IO 設定保底與上限；它與程序間隔離不同，共享快取與 RPC 執行緒池無法隔離，高負載任務仍可能影響低負載任務的延遲。[12] 

查詢併發與排隊透過 `max_concurrency`、`max_queue_size`、`queue_timeout` 設定；排隊參數以單個 FE 為粒度，多 FE 叢集要按 FE 數量換算。[13] 4.x 不再接受 2.x / 3.x 的 `cpu_share`、`memory_limit` 這些屬性，改用百分比形式的參數。[12] 效果要在併發測試中確認。

### 4.3 系統訊號對回業務影響：日誌與可觀測性

介面報錯上漲之後，研發通常需要先看錯誤集中在哪個服務、版本與地區，再看受影響的訂單或使用者。Doris 可以把日誌檢索與業務彙總放在同一條查詢鏈路裡。

對於需要按關鍵詞檢索的日誌，可以評估倒排索引。它是欄級的二級索引，底層基於 CLucene；`MATCH_ANY`、`MATCH_ALL`、`MATCH_PHRASE` 這類全文檢索運算子需要帶分詞器的倒排索引。[14] 短語查詢 `MATCH_PHRASE` 要啟用索引加速，需要設定 `"support_phrase" = "true"`。[15] 另外，4.1.5 起禁止建立 V1 格式的倒排索引，新索引應使用 V2 或 V3。[16] 收益與欄位選擇、分詞和查詢謂詞有關，應結合執行計畫與實際寫入開銷判斷。

耗時指標要保留適當的統計粒度。各小時的 P99 不能透過平均得到全天 P99，因為不同小時的樣本量與延遲分布可能差異很大。需要跨小時合併時，應基於原始樣本或可合併的分布統計重新計算。

### 4.4 2025–2026 版本演進對適用邊界的擴張與不變底線（2027-01 核實）

2025 至 2026 年間，Apache Doris 歷經 3.1、4.0 到 **4.2.0（2026-12-14）** 的大幅迭代，明顯拓寬了「半結構化日誌、湖倉分析與 AI 混合檢索」這三個原本偏弱的區域（文件依據）[21][22]：

- **半結構化日誌與 Agent Observability**：Doris 3.1 引入 `VARIANT` 稀疏欄與 Schema Template，Doris 4.2.0 進一步新增面向 Agent Trace 的 `VARIANT` 值索引、對象儲存新索引結構與強化版 OpenTelemetry 整合，能以單一 SQL 引擎承載高吞吐的動態 JSON 追蹤與關鍵字檢索（Apache Doris 4.2.0 發布說明與 2026 Recap）[21][22]。搭配 OpenTelemetry 成為跨分散式系統的統一遙測標準（InfoQ，2026-02-20）[23]，Doris 在「事件流＋追蹤日誌」場景的競爭力比 2.x 時代強上一個量級。
- **湖倉一體與即時攝取**：Doris 4.2 擴充了 Iceberg V3 相容性、支援 Paimon 寫入與行級修改，並提供 Python UDF、更細粒度的快取與計算群組（Compute Group）管理，且在 2026 Recap 中推進單條 SQL 同步資料庫的即時攝取路徑[21][22]。若上游搭配 **Apache Kafka 4.0/4.2**（移除 ZooKeeper 的 KRaft 架構與 Share Groups）[24][25] 或 **Apache Flink CDC 3.7**，整體即時鏈路的組件數量可以進一步精簡。
- **混合檢索與多模態**：Doris 4.0–4.2 整合向量檢索、全文檢索與 Lance 多模態存取，讓「結構化過濾＋語意檢索」不必拆成兩套系統[21]。

但即便進化到 4.2.0，**本文第二節的第一性原理邊界並未改變（分析）**：Doris 依然不是高併發、低延遲、強一致分散式事務的 OLTP 核心帳務庫。把訂單扣款或庫存鎖寫進 Doris 仍是錯誤選型；新版本擴大的是「事件、日誌、湖倉與 AI 檢索」的合併半徑，而不是把 OLTP 與 OLAP 混為一談。

## 五、計算放在哪一層

| 計算方式 | 適用情況 | 主要代價 |
|---|---|---|
| 查詢明細時計算 | 時間範圍可控、口徑經常變、需要下鑽 | 查詢反覆掃描和關聯 |
| 匯入時聚合 | 維度穩定、指標可以合併 | 更正、撤銷和重放需要額外設計 |
| 同步物化視圖 | 單表聚合，要求與基礎表強一致 | 只支援單表 SELECT，不支援 JOIN；同一張表上物化視圖太多會拖慢匯入[17] |
| 非同步物化視圖 | 大量查詢重複使用同樣的聚合或 JOIN，可接受最終一致 | 刷新成本、刷新延遲 |
| 定時計算結果表 | 複雜規則、明確的更新週期、需要可控重算 | 排程、補數、結果發布和冪等 |
| 串流處理後寫入 Doris | 事件時間視窗、複雜狀態和定時觸發 | 狀態恢復、亂序處理和額外運維 |

同步與非同步物化視圖的差別，正好對應第一節的「彙總刷新」時間點。同步物化視圖由 Doris 自動維護，寫入時與基礎表保持強一致，只有同步完成後相關命令才結束。[17] 非同步物化視圖本質上是一張內部表，刷新任務執行時透過 `INSERT OVERWRITE` 寫入最新結果；它最終一致，不能即時同步。[3]

非同步物化視圖的刷新可以拆成三個設定：

- **刷新方式**：`COMPLETE` 刷新所有分區；`AUTO` 嘗試增量刷新，只刷新自上次物化以來有變更的分區，無法偵測變更時退回全量刷新。[18]
- **觸發方式**：手動、定時（`ON SCHEDULE`），以及 2.1.4 起支援的 `ON COMMIT`，即基礎表資料變更後自動觸發刷新；`ON COMMIT` 的刷新分區範圍與定時觸發相同。[18]
- **分區**：要做分區增量刷新，物化視圖的定義 SQL 與分區欄需要滿足分區推導條件，例如至少一個基礎表是分區表。[18]

Doris 判斷哪些分區需要刷新時，會記錄上次成功刷新時所用基礎表分區的版本，下次刷新時比較版本是否變化。[19] 由此可以推出（這是推論，不是官方原文）：增量的單位是分區。如果物化視圖按天分區，今天的基礎資料每分鐘都變，頻繁刷新仍可能重複重算今天整個分區。上線前，應同時驗證刷新範圍、刷新耗時與允許的資料延遲。

彙總表應盡量保存可重算的組成部分。支付成功率可以分別存成功數與嘗試數，跨渠道彙總時重新相除。僅保存比率，後續常會出現「對不同樣本量的比率再取平均」的錯誤。

## 六、用一條 SQL 看清即時指標的邊界

假設 `pay_attempt_current` 是 Unique Key 表，每個支付嘗試只保留一條最新記錄。以下示例查詢最近 15 分鐘發起的支付嘗試，目前分別處於什麼狀態。

```sql
SELECT
    channel,
    COUNT(*) AS attempt_count,
    SUM(CASE WHEN status = 'SUCCESS' THEN 1 ELSE 0 END) AS success_count,
    SUM(CASE WHEN status = 'FAILED' THEN 1 ELSE 0 END) AS failed_count,
    SUM(CASE WHEN status = 'PENDING' THEN 1 ELSE 0 END) AS pending_count,
    ROUND(
        SUM(CASE WHEN status = 'SUCCESS' THEN 1 ELSE 0 END)
        * 1.0 / NULLIF(COUNT(*), 0),
        4
    ) AS success_ratio_as_of_now
FROM pay_attempt_current
WHERE attempt_time >= NOW() - INTERVAL 15 MINUTE
  AND attempt_time < NOW()
GROUP BY channel;
```

這條 SQL 有三層口徑需要寫清楚：

1. **粒度是支付嘗試。** 同一個訂單重試兩次，就有兩次嘗試。
2. **分母包含待處理資料。** 一個處理較慢的渠道，即使最終成功率正常，短視窗內的目前成功佔比也可能偏低。
3. **它只能看到已可見的資料。** 若走 Group Commit `async_mode`，或匯入尚未 `VISIBLE`，最近幾秒嘗試可能還查不到。[1][4]

如果問題是「最近 15 分鐘實際成功了多少筆」，應按支付成功事件時間統計，讀事件明細表：

```sql
SELECT
    channel,
    COUNT(DISTINCT event_id) AS success_event_count
FROM pay_event_detail
WHERE event_type = 'PAY_SUCCESS'
  AND event_time >= NOW() - INTERVAL 15 MINUTE
  AND event_time < NOW()
GROUP BY channel;
```

這裡用 `COUNT(DISTINCT event_id)`，是因為 Duplicate Key 明細表不會替你去掉重複事件。[6] 用 `COUNT(*)` 會把重複投遞的成功事件算兩次。前提是重複投遞沿用同一個 `event_id`；如果上游為同一筆支付生成了不同的事件 ID，查詢端的去重也無法識別。

如果問題是「哪個渠道的最終支付成功率下降」，可以比較已經留出處理時間的嘗試批次，同時展示仍未到達終態的數量。監控告警還應結合最小樣本量與資料到達狀態，避免在資料來源中斷時把空視窗解釋成業務故障。以上兩條 SQL 用於說明指標口徑，未在實際叢集執行。

## 七、生產環境中，最容易失真的四個地方

**重複資料。** Kafka 的消費與匯入語義，和業務事件是否重複，是兩個層面。Routine Load 透過兩個機制保證 Kafka 資料的 Exactly-Once 消費：每個 Task 提交交易時，把消費進度寫入 FE edit log；提交前檢查該 Task 是否仍在任務清單中，否則拒絕提交。[20] 這個保證只針對單一 Routine Load 作業消費 Kafka，不會去掉上游重複發出的業務訊息。

另一個機制是匯入 Label：在同一個資料庫內，重新提交相同 Label 會去重該次匯入。[1] 它防止的是同一次匯入被重試，同樣不處理業務事件重複。建議定義業務事件 ID，並驗證消費者恢復、重試與歷史回灌後，金額與計數仍然正確。

**遲到與亂序。** 最新狀態表需要判斷哪個版本更新，這靠 Sequence 欄；事件明細需要判斷事件屬於哪個業務時間。今天才到達的昨日事件，可能需要修正昨日報表。報表允許修訂多久、定稿後如何做調整，應有明確的業務約定。

**多表到達進度不同。** 訂單與支付分別匯入時，可能短暫出現支付已到、訂單未到的情況。每個匯入交易各自進入 `VISIBLE`，[1] 兩張表分別匯入時，各自的可見進度不需要一致（推論）。 看板可以展示資料的新鮮度；正式對帳需要按各來源的完整處理進度確定統一截止點。僅觀察最新一條事件的時間，無法判斷更早的資料是否已經到齊。

**歷史規則與維度變化。** 商品類目、廣告歸因規則與實驗分組都可能改變。需要重現歷史結果時，應保留當時的規則版本、維度快照與統計截止時間。

## 八、如何驗收一個 Doris 即時分析專案

| 驗收維度 | 建議驗證方法 |
|---|---|
| 資料新鮮度 | 分別測量源端產生到匯入提交、提交到 `VISIBLE`、明細到彙總刷新的延遲，取 P95/P99 |
| 查詢體驗 | 按真實看板與介面併發執行，記錄查詢 P95/P99、排隊與逾時 |
| 指標正確性 | 用一組可人工核對的資料，覆蓋重複、遲到、亂序、刪除、退款與維度更正 |
| 持續負載 | 同時執行匯入、查詢、彙總刷新與背景合併，觀察高峰期表現 |
| 補數與恢復 | 模擬消費重啟、積壓恢復與歷史回灌，核對同一批業務事實是否被重複統計 |
| 結果可解釋性 | 從一個異常指標下鑽到構成它的事件或訂單，核實分子、分母與時間範圍 |

資料新鮮度和查詢耗時要分別驗收。一個看板可能在 300 毫秒內返回十分鐘前的資料，也可能花 3 秒讀到剛入庫的明細。前者查詢快，後者資料更新快。業務應分別約定兩個目標，再把採集、訊息排隊、匯入可見、結果刷新與展示快取的時間計入相應環節。

落地時，可以先挑一個能體現多維分析價值的場景，例如電商支付監控。先同步支付嘗試目前狀態與支付事件明細，定義「發起時間口徑」與「成功發生時間口徑」，跑通從渠道異常下鑽到訂單的流程。之後根據真實查詢壓力決定哪些指標值得預聚合，再用重複、遲到與回放資料驗證結果。

## 九、邊界與未驗證項

- 本文依據 Apache Doris 官方文件整理，範例 SQL 沒有在任何叢集上執行，也沒有做延遲或效能實測。
- 文件版本：本文引用的官方頁面多為 4.x 文件，物化視圖刷新設定部分同時參考了 3.x 文件的結構。不同小版本的預設值與屬性名稱可能不同，例如 Workload Group 的參數在 4.x 已經改變。[12] 落地前請以目標版本的文件為準。
- 「分區增量刷新可能重算整個分區」是根據官方刷新機制的推論，不是文件逐字說明。
- 點查與交易的邊界是選型判斷。Doris 具備高併發點查與顯式交易能力。本文不是說它不能做，只是不建議為交易鏈路選它。
- Workload Group 隔離效果、倒排索引收益與物化視圖刷新成本，都取決於資料量與叢集規模，須實地驗證。

## 十、延遲語義的驗收資料示例

第八節要求分別驗收資料新鮮度與指標正確性。下面用一組合成資料，示範怎樣把重複、遲到與亂序放進驗收表。所有時間與筆數都是虛構範例，未在實際叢集執行。

| `event_id` | `event_time` | `ingest_time` | `visible_time` | 說明 |
|---|---|---|---|---|
| `e1` | 10:00:05 | 10:00:08 | 10:00:12 | 正常到達 |
| `e1` | 10:00:05 | 10:00:15 | 10:00:18 | 重複投遞，沿用同一個 `event_id` |
| `e2` | 10:00:40 | 10:02:10 | 10:02:15 | 遲到事件，跨過 10:01 視窗才到達 |
| `e3` | 10:01:02 | 10:01:04 | 10:01:08 | 正常到達，但早於 `e2` 進入系統 |

這四筆資料在 10:02:20 查詢 10:00–10:01 視窗時，會把三種語義區分開：

- **新鮮度**：單看端到端延遲，正常事件 `e1` 從產生到 `VISIBLE` 是 7 秒；遲到事件 `e2` 是 95 秒。兩者必須分開統計，否則遲到資料會把匯入延遲拉歪。
- **去重**：在 Duplicate Key 明細表上，`COUNT(*)` 得到 3 筆，`COUNT(DISTINCT event_id)` 得到 2 筆（`e1` 與 `e2`）。驗收時要把兩種計數都跑一次，確認查詢口徑一致。
- **時間軸**：按 `event_time` 查 10:00–10:01，10:01:10 查到 1 筆，10:02:20 查到 2 筆。按 `ingest_time` 查，`e2` 會落在 10:02–10:03。驗收前要先約定哪個時間軸是正式口徑。

## 十一、失真場景的排查步驟

第七節列出四個容易失真的地方。遇到看板數字對不上時，可以按下面的順序排查。這些步驟是工程建議，依實際叢集工具調整。

| 失真場景 | 先看什麼 | 怎樣確認 | 不要急著下什麼結論 |
|---|---|---|---|
| 重複資料 | 同一 `event_id` 在明細表出現幾次 | 比較 `COUNT(*)` 與 `COUNT(DISTINCT event_id)`，再回查上游是否發出兩個不同 ID | 不要因為 Routine Load 支援 Exactly-Once，就假設業務事件沒重複 |
| 遲到與亂序 | `event_time` 與 `ingest_time` 的差值分布 | 檢查歷史視窗數字是否仍在變動，以及 Unique Key 表是否設定 Sequence 欄 | 不要把昨天的數字變動直接當成匯入故障 |
| 多表到達進度不同 | 訂單表與支付表各自的最近 `VISIBLE` 時間 | 比對兩張表在同一個業務視窗的到達水位，檢查是否有單表積壓 | 不要只看最新一條事件的時間，就以為更早的資料已到齊 |
| 歷史規則與維度變化 | 維度表更新時間與規則版本 | 用固定快照日期重跑同一段明細，對照當時留存的報表 | 不要用今天的類目或歸因規則重算上月，再怪上月報表錯了 |

排查結束後，把這次漏掉的檢查寫回驗收資料集。這樣下一次發版或補數前，就能先抓到同類失真。

## 十二、強反方辯護：如果業務就想要「一個庫搞定交易加分析」，HTAP 為什麼在多數團隊走不通？

站在業務研發與小團隊負責人的最強反方立場，堅持把交易系統（OLTP）與分析引擎（OLAP，如 Doris）拆成兩套系統，其實代價不小：

1. **雙寫與同步延遲本身就是最痛的故障源**：多一條 CDC 鏈路就多一層延遲、結構漂移與對帳工作；對剛起步的團隊而言，直接對主庫或唯讀從庫查報表，至少「口徑永遠與交易一致」，零同步誤差。
2. **「即時」常是管理層的焦慮，不是真實的決策瓶頸**：很多時候團隊花三個月建 Doris 即時看板，最後管理層其實每天只在早上九點看一次昨日彙總。
3. **兩套引擎等於兩套 SQL 方言、兩套權限與兩套值班技能**：研發必須同時懂 MySQL 索引與 Doris 分桶／物化視圖，認知負擔直接翻倍。

**正面回應**：在資料量低於千萬列、查詢併發低且從庫讀寫互不干擾的早期階段，**直接用交易庫的唯讀從庫做報表確實更省事，不該為了「即時架構」而強上 Doris**。真正需要拆分的轉折點，是當多維下鑽查詢開始拖慢從庫複製延遲、或業務必須把「狀態表」與「高吞吐只追加事件明細」放在一起秒級關聯分析時——這時若硬撐在單一交易庫上，遲早會把線上交易拖垮。

## 十三、留給讀者的幾個問題

1. 業務方要求「即時看到最新資料」時，他們真正需要的究竟是「3 秒內可見」，還是「不要等到明天凌晨 T+1 才看到」？這兩者的架構成本差了至少一個數量級。
2. 你現在的 Doris 看板上，如果同步鏈路突然卡住 15 分鐘，看報表的人會立刻看到「資料已過期」的醒目警告，還是會盯著一張看似正常的舊圖表做出錯誤決策？
3. 有沒有哪個正在跑在 Doris 上的高頻點查，其實本該留在交易庫或快取裡，只是因為「資料已經同步進來了」就被順手接上去了？

**延伸思考**：關於資料進 Doris 之後如何建立以新鮮度為第一條告警的指標監控，見[資料已即時同步進 Doris，如何構建業務指標監控](https://d94807974-commits.github.io/posts/doris-business-metric-monitoring/)；關於前端如何安全存取分析引擎，見[資料庫透過 HTTP 提供存取的三類能力](https://d94807974-commits.github.io/posts/http-database-access-three-capabilities/)。

## 參考資料

1. Apache Doris，[Load Transactions](https://doris.apache.org/docs/4.x/key-features/load-transaction/)。匯入交易狀態 `PREPARE` → `PRECOMMITTED` → `COMMITTED` → `VISIBLE`；資料在 `COMMITTED` 時已落盤但不可讀，`VISIBLE` 後才可查詢；同資料庫內相同 Label 重新提交會去重該次匯入。查核日期：2026-12-10。
2. Apache Doris，[Transactions](https://doris.apache.org/docs/4.x/data-operate/transaction/)。顯式交易內不支援查詢與 DDL；只支援 READ COMMITTED；單條語句在開始時取得快照。查核日期：2026-12-10。
3. Apache Doris，[Async Materialized View Overview](https://doris.apache.org/docs/4.x/query-acceleration/materialized-view/async-materialized-view/overview/)。非同步物化視圖是 MTMV 類型的內部表，刷新時以 `INSERT OVERWRITE` 寫入；與基礎表最終一致，不能即時同步；同步物化視圖為即時增量刷新。查核日期：2026-12-10。
4. Apache Doris，[Group Commit](https://doris.apache.org/docs/4.x/key-features/group-commit/)。`sync_mode` 與 `async_mode` 的返回時機；`group_commit_interval_ms` 預設 10 秒，`group_commit_data_bytes` 預設 128 MB。查核日期：2026-12-10。
5. Apache Doris，[High-Concurrency Point Query](https://doris.apache.org/docs/4.x/query-acceleration/high-concurrent-point-query/)。預設列式儲存與查詢規劃路徑不適合類 KV 請求；行存與 SHORT-CIRCUIT 路徑。查核日期：2026-12-10。
6. Apache Doris，[Duplicate Key Model](https://doris.apache.org/docs/4.x/table-design/data-model/duplicate/)。預設模型，保留所有原始記錄，不去重、不聚合。查核日期：2026-12-10。
7. Apache Doris，[Unique Key](https://doris.apache.org/docs/4.x/key-features/unique-key/)。每個主鍵一列；2.1 起預設 Merge-on-Write；Sequence 值相等時退回載入順序；分區欄必須是 Unique Key 的子集。查核日期：2026-12-10。
8. Apache Doris，[Aggregate Model](https://doris.apache.org/docs/4.x/table-design/data-model/aggregate/)。匯入與背景合併階段預聚合，查詢時按聚合鍵做最終聚合。查核日期：2026-12-10。
9. Apache Doris，[Concurrent Update Control for the Unique Key Model](https://doris.apache.org/docs/4.x/data-operate/update/unique-update-concurrent-control/)。MVCC 版本號決定覆蓋順序；Sequence 欄由使用者指定替換順序，只支援 Unique 模型；`UPDATE` 預設不併發。查核日期：2026-12-10。
10. Apache Doris，[BITMAP](https://doris.apache.org/docs/dev/sql-manual/basic-element/sql-data-types/aggregate/BITMAP/)。BITMAP 可作為非 Key 欄；即時場景不使用全域字典時 `bitmap_hash()` 可能有約千分之一誤差。查核日期：2026-12-10。
11. Apache Doris，[HLL Approximate Deduplication](https://doris.apache.org/docs/4.x/query-acceleration/distinct-counts/hll-approximate-deduplication/)。誤差範圍約 1%–2%。查核日期：2026-12-10。
12. Apache Doris，[Workload Group](https://doris.apache.org/docs/4.x/admin-manual/workload-management/workload-group/)。程序內邏輯隔離 CPU、記憶體與 IO；共享元件無法隔離；2.x / 3.x 屬性遷移到 4.x。查核日期：2026-12-10。
13. Apache Doris，[Concurrency Control and Queuing](https://doris.apache.org/docs/4.x/admin-manual/workload-management/concurrency-control-and-queuing/)。`max_concurrency`、`max_queue_size`、`queue_timeout`；排隊參數以單個 FE 為粒度。查核日期：2026-12-10。
14. Apache Doris，[Inverted Index](https://doris.apache.org/docs/4.x/key-features/inverted-index/)。欄級二級索引，基於 CLucene；MATCH 運算子需要帶分詞器的倒排索引。查核日期：2026-12-10。
15. Apache Doris，[Full-Text Search and Query Acceleration Operators](https://doris.apache.org/docs/4.x/table-design/index/inverted-index/search-operators/)。`MATCH_PHRASE` 的索引加速需要 `"support_phrase" = "true"`。查核日期：2026-12-10。
16. Apache Doris，[Inverted Index (Text Search)](https://doris.apache.org/docs/4.x/table-design/index/inverted-index/overview/)。4.1.5 起禁止建立 V1 倒排索引，新索引使用 V2 或 V3。查核日期：2026-12-10。
17. Apache Doris，[Sync Materialized View](https://doris.apache.org/docs/4.x/query-acceleration/materialized-view/sync-materialized-view/)。寫入時與基礎表保持強一致；只支援單表 SELECT；同一張表上物化視圖太多會拖慢匯入。查核日期：2026-12-10。
18. Apache Doris，[Creating, Querying, and Maintaining Asynchronous Materialized Views](https://doris.apache.org/docs/4.x/query-acceleration/materialized-view/async-materialized-view/functions-and-demands/)。`COMPLETE` / `AUTO` 刷新方式；手動、定時與 `ON COMMIT`（2.1.4 起）觸發；分區增量刷新條件。查核日期：2026-12-10。
19. Apache Doris，[Async Materialized View FAQ](https://doris.apache.org/docs/4.x/query-acceleration/materialized-view/async-materialized-view/faq/)。記錄上次成功刷新所用基礎表分區版本，下次比較版本判斷需要刷新的分區。查核日期：2026-12-10。
20. Apache Doris，[Routine Load Principles and Best Practices](https://doris.apache.org/docs/4.x/data-operate/import/load-best-practices/routine-load-best-practices/)。微批次消費；消費進度持久化與提交校驗實現 Exactly-Once。查核日期：2026-12-10。
- [21] Apache Doris 官方文件，Release 4.2.0（2026-12-14）：<https://doris.apache.org/releases/v4.2/release-4.2.0/>
- [22] Apache Doris 官方頁面，2026 Community Recap（2026-12）：<https://doris.apache.org/community/recap/2026/>
- [23] InfoQ，OpenTelemetry Project Publishes “Demystifying OpenTelemetry” Guide to Broaden Observability Adoption（2026-02-20）：<https://www.infoq.com/news/2026/02/opentelemetry-observability/>
- [24] InfoQ，Kafka 4.0: KRaft Simplifies Architecture（2025-04-08）：<https://www.infoq.com/news/2025/04/kafka-4-kraft-architecture/>
- [25] Apache Kafka 官方部落格，Apache Kafka 4.2.0 Release Announcement（2026-02-17）：<https://kafka.apache.org/blog/2026/02/17/apache-kafka-4.2.0-release-announcement/>
- [26] Apache Doris 官方生態發布總覽（含 Doris MCP Server、Kafka/Flink Connector 等）：<https://doris.apache.org/releases/all-release/>

