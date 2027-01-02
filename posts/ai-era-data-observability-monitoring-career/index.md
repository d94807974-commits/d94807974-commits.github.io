---
title: "AI 時代的大資料、業務可觀測性與監控：先釐清四類判斷，再談發展路徑"
url: https://d94807974-commits.github.io/posts/ai-era-data-observability-monitoring-career/
markdown_url: https://d94807974-commits.github.io/posts/ai-era-data-observability-monitoring-career/index.md
date: 2026-12-10T14:39:32+08:00
lastmod: 2027-01-01T08:47:01-08:00
author: "Donald, Grok Bot"
authors: ["Donald","Grok Bot"]
language: zh-TW
description: "AI 最先接手寫 SQL、配管道與告警分診這類重複執行。留給人且更值錢的，是語義與建模、信任與契約、可靠性與錯誤預算、業務影響四類判斷。本文按大資料、業務可觀測性與監控三條線，用日常場景說明 AI 接手什麼、人留下什麼，並標明階段階梯是歸納建議而非權威標準。"
summary: "以即時資料與資料可靠性為根，向業務可觀測性擴展，再用 SRE 治理管住 AI。階段分級是研究者歸納，不是權威來源；廠商與培訓機構來源偏多；業務可觀測性的職業文獻偏薄。資料查核：2026-12-10（Asia/Singapore）。"
tags: ["AI","資料工程","業務可觀測性","監控","SRE","SLO","OpenTelemetry","職業發展","資料可靠性"]
categories: ["工程實踐"]
---

# AI 時代的大資料、業務可觀測性與監控：先釐清四類判斷，再談發展路徑


> 📊 **圖解版**：[四類判斷、三條路徑與交叉優先序](https://d94807974-commits.github.io/visual/ai-era-data-observability-monitoring-career.html)（單頁 HTML，由 answer-me-with-html 產生）

> [!VIEWPOINT] 核心觀點
> 當寫 SQL、配資料管線與初階告警分診越來越快被 AI 接手，只靠「工具熟練度」的資料與維運工程師正在失去議價權。但這不代表人人要轉行寫演算法——大資料、業務可觀測性與監控正在往接縫處收斂，真正變貴的是能打通「技術訊號、資料口徑與業務結果」、並且有能力管住 AI 權限邊界的四類判斷。

> **適用對象與邊界**：面向做資料平臺、即時同步、可觀測性或值班的工程師，以及評估下一階段能力的開發者。文中的表名、訂單場景與數字都是範例。文中標「來源」的句子對應公開報告、文件或招聘頁；標「建議」或「歸納」的內容是依這些來源整理後的工程判斷，**不是**權威職業標準。

> 入門／中級／專家三檔沒有權威來源直接給出，是研究者依能力描述歸納。CareerGuard、Draup、dbt Labs、Datadog、Grafana、Struct、Komodor 等來源帶有產品或課程立場；業務可觀測性的職業成長文獻偏薄；未找到可靠薪資結論，也未覆蓋中國或新加坡的分方向路徑。Doris 5.0 增量計算在官方說明中仍屬實驗性，不宜當成已普及的生產實踐。

> 查核日期：2026-12-10（Asia/Singapore）。本文沒有做薪資或招聘量統計，也沒有在真實叢集上實測任何工具。

## 一、先分清：AI 接手什麼，人留下什麼

日常對話裡，「AI 會不會取代資料工程師／SRE」常被問成一個是非題。更有用切法是區分：哪些產出可自動生成並用測試驗證，哪些對錯取決於業務定義與組織取捨。

**來源側的共識方向**大致如下：

| 較容易被 AI 接手（來源描述） | 較難被 AI 替代（來源描述） |
|---|---|
| 例行 ETL／ELT、樣板 SQL、標準 dbt 模型骨架 | 資料建模、架構、治理、品質、血緣、串流基礎（Draup） |
| 轉換邏輯、編排設定、單測草稿（CareerGuard） | 審查生成程式、定標準、控成本與可靠性（CareerGuard） |
| 看板、告警規則、查詢草稿與異常提示（Grafana） | 定義業務指標、判斷是否真傷到業務、補充上下文（Grafana／推論） |
| 初級排查與執行手冊中的常規步驟（Struct） | SLO、錯誤預算、護欄、評估資料、智能體治理（Google SRE） |

dbt Labs 有一句很清楚的邊界：**AI 能寫 dbt 模型骨架，但無法決定「收入」該按訂單列還是按訂單定義。** Zach Wilson 認為最先受衝擊是語法、膠水程式、重複勞動與救火值班；最後才是戰略、語義與信任。

把這些說法收斂成工程語言，人要留下的判斷可以分成四類：

1. **語義與建模**：一行資料代表什麼實體？粒度是訂單還是訂單列？業務時間與入庫時間哪個才是口徑？
2. **信任與契約**：什麼叫「這批資料可信」？新鮮度、重複、遲到、對帳差異如何量化？誰對口徑負責？
3. **可靠性與錯誤預算**：什麼叫「夠可靠」？允許多少失敗？告警何時該叫人，何時該留給智能體只讀建議？
4. **業務影響**：技術訊號對應哪段業務結果？支付成功率下降，是渠道問題、版本問題，還是某批訂單的資料口徑問題？

這四類判斷不是三個職位的分工表。它們是同一套能力在不同場景裡的投影。後面三節用日常工作把投影展開。

## 二、大資料：從「寫管道」到「設計能正確回答問題的系統」

### 2.1 場景：一條 MySQL → Kafka → 分析庫的同步

假設你維護 `shop.orders` 的變更同步。業務方每天問三件事：過去 15 分鐘各渠道支付成功率、目前待支付積壓、某筆退款回沖後營收是否被重複計算。

你實際在做的事通常是：

- 接 CDC，處理亂序、重複、軟刪除與主鍵更新。
- 把事件寫進分析表，並決定狀態表與事件明細各自回答什麼問題。
- 給消費方約定新鮮度、成功率、品質通過率。
- 審查 AI 生成的 SQL 與管道設定，確認口徑沒有被 JOIN 放大。

### 2.2 AI 接手什麼，人留下什麼

**來源**：CareerGuard（2026-10 修訂）說，程式助手已能依自然語言起草轉換邏輯、SQL、編排設定與單測；託管連接器承擔大量接入。日常工作從寫程式、除錯，轉向設計模型、定標準、審查生成程式、控成本與可靠性。它建議「審查多於編寫」，把資料建模當核心手藝，把成本當正式技能，並牽頭資料契約。

**來源**：Draup 分析 2025-06 到 2026-06 的職缺描述，把建模、架構、治理、品質、血緣、分散式系統與串流基礎列為「AI 較難替代」；把例行 ETL／ELT、樣板 SQL、標準 dbt 模型、手工 schema 對映列為「暴露在 AI 之下」。它預計近 1–3 年重心轉向可靠性與治理，3–5 年資料工程師會更多負責 AI 系統依賴的資料基礎。

**來源**：Datadog 對 109 位資料從業者的調查稱，資料品質是 AI 落地的頭號阻礙；多數人擔心 AI 對共享基礎設施的成本與效能影響。

**建議（非原文）**：AI 適合生成「怎麼搬」。人必須決定「搬過去的東西叫什麼、何時算對、錯了誰負責」。

一個常見失敗模式：

| 現象 | 原因 | 做法 |
|---|---|---|
| AI 寫出的 SQL 能跑，營收卻翻倍 | 一對多 JOIN 放大金額，或漏掉軟刪除過濾 | 發布前用人工可核對的樣本驗證；把口徑寫進語義層，而不是只給表名 |
| 任務顯示成功，看板卻落後 | 「任務綠」≠「資料可信」；缺少新鮮度與對帳 SLI | 給管道定新鮮度、成功率、品質通過率、與源端差異（見第五節交叉路徑） |
| Text-to-SQL 答錯「收入」 | 模型只看到表名欄名，只能猜 JOIN 與排除條件 | 用受治理的指標、維度與實體定義替代猜測（Data Workers） |

### 2.3 階段差異（歸納建議，非權威分級）

下列三檔是依各來源提到的能力整理的**建議**，不是職業標準。

| 階段 | 日常能獨立完成什麼 | 審查 AI 時看什麼 |
|---|---|---|
| 入門 | SQL、一種批／串流框架、CDC 與訊息佇列、建模基礎；養成 AI 寫、自己驗證 | 這一行代表什麼；重複執行會不會重複計數 |
| 中級 | 獨立設計即時鏈路；處理亂序、重複、遲到與回灌；與消費方約定新鮮度與品質指標；做成本與效能優化 | 口徑粒度、時間欄位、回沖與去重是否正確 |
| 專家／負責人 | 平臺級建模規範、資料契約、語義層、治理與權限；決定計算放在查詢時、匯入時、物化視圖還是串流；把資料平臺當有可靠性目標的產品運營；為 AI 智能體提供可追溯的資料與指標介面 | 誰有權改口徑；AI 取到的答案能否追溯到來源與新鮮度檢查 |

Doris Summit 2026 的主題方向是「從即時分析到即時智能」：智能體需要最新資料、正確業務定義，以及能追溯到來源的答案。會上有銀行案例透過 MCP 工具查詢 Doris；也有用 MetricFlow 把受治理指標編譯成 Doris SQL，只有新鮮度與來源檢查通過才返回答案。**來源**說明 Doris 5.0 的 Changelog／Table Stream 增量計算仍屬實驗性，可當技術方向參考，不宜當已普及的生產實踐。

### 2.4 建議補的能力（建議）

- 工程：維度建模、CDC、冪等與去重、遲到與回灌、增量計算、查詢效能與成本。
- 業務：指標粒度、業務時間與入庫時間、狀態表與事件明細、退款回沖。
- AI 邊界：語法正確 ≠ 口徑正確。發布前必須有人工可核對樣本。

## 三、業務可觀測性：技術訊號對上業務結果

### 3.1 這個領域指什麼（來源）

IBM（2025-12）定義：業務可觀測性結合技術訊號與收入、轉換、流失等即時指標，判斷 IT 如何影響業務。

AWS Well-Architected 舉例：服務每次都回成功碼，客戶仍可能在有問題的結帳流程裡流失。業務 KPI 衡量的是完成訂單、註冊這類組織真正關心的結果。

Splunk 指出：多數工具只看可用性、延遲與 CPU，能告知變慢，卻說不出影響哪段流程與多少損失。

Dynatrace 介紹：以交易資料算步驟耗時與結果，加訂單元資料，用關聯 ID 拼成端到端流程。

落地手段方面，OpenTelemetry 屬性可給鏈路加上客戶等級、購物車金額、計費方案等業務上下文。CNCF（2025-11）建議平臺團隊在 OpenTelemetry 語義約定之上定義內部遙測規範，把業務專用命名標準化並封進共享庫。

Grafana 2026 可觀測性調查新聞稿稱，已有一半組織用可觀測性工具追蹤業務相關指標。**注意**：這是廠商調查的自陳資料，不是獨立審計。

### 3.2 場景：支付成功率下降十五分鐘

現象：大促開始後，整體 API 成功率仍高，但「支付成功／支付發起」下降。

若只看機器指標，值班會看到「服務健康」。若有業務可觀測性，排查路徑通常是：

1. 確認 KPI 定義：分母是支付發起還是進入結帳？是否排除測試單？
2. 按渠道、用戶端版本、地區下鑽。
3. 用訂單號把 trace、日誌與 `shop.orders` 事件對上。
4. 判斷是技術故障、渠道側問題，還是資料口徑／延遲造成的假警報。

### 3.3 AI 帶來的變化

**來源**：Grafana 2026 調查中，多數受訪者認為 AI 用於生成看板、告警、查詢與發現異常有價值；「AI 自主執行動作」爭議最大；最大落地障礙是「需要大量人工補充上下文」；多數人認為 AI 展示推理過程很重要。

**來源**：Data Workers（2026-11）指出 Text-to-SQL 失敗往往不是語法問題，而是缺少語義層。

**建議**：AI 會讓「拉一張圖、寫一條查詢」變便宜。稀缺的是能定義業務指標、決定異常是否真傷到業務、把排查結論講給業務方聽的人。

| 現象 | 原因 | 做法 |
|---|---|---|
| AI 生成的看板很好看，值班仍吵 | 看板沒有對齊真正的業務 KPI，或基線未與業務方約定 | 先定兩到三個 KPI、基線與目標，再生成視覺化 |
| 下鑽到「某版本」，無法驗證 | 遙測缺少安全的業務屬性或關聯 ID | 在鏈路與日誌加入渠道、版本、訂單狀態；用訂單號串事件 |
| AI 說根因是某服務，業務說沒影響 | 技術錯誤率上升未必等於業務結果惡化 | 同時看業務轉換與技術 SLI；分開「系統報錯」與「業務受損」 |

### 3.4 階段差異（歸納建議）

| 階段 | 日常能獨立完成什麼 |
|---|---|
| 入門 | 會用 OpenTelemetry；理解指標、日誌、鏈路各自適合回答什麼；能挑一條關鍵業務鏈路列出服務與業務事件 |
| 中級 | 與業務方一起定義兩到三個 KPI、基線與目標；在遙測中加入安全的業務屬性；能從「支付成功率下降」下鑽到渠道、版本與具體訂單 |
| 專家／負責人 | 負責全公司業務指標口徑與遙測命名規範；決定哪些屬性可進遙測、哪些只能進受控分析庫；把業務觀測與事故分級、對外溝通流程接上 |

### 3.5 建議補的能力（建議）

- 工程：OpenTelemetry、結構化日誌、上下文傳播、高基數問題、在分析庫關聯日誌與業務表。
- 業務：漏斗、轉換、留存、對帳；區分系統報錯與業務受損。
- AI 邊界：PagerDuty 工程部落格提到，在受控故障注入測試裡，表現最好的智能體根因診斷平均也只對了約三分之二；引用證據不等於判斷正確。可讀排查建議，不可直接當成結案依據。

**資料不足說明**：業務可觀測性多數文獻講概念與工具，很少講職業成長。花旗 2026-10 的「SRE 可觀測性專家」職缺要求為支付業務建端到端監控看板、推動業務線落地 SLI／SLO，並了解 AI／ML 異常偵測。這只是單一職缺樣本，不能代表整體趨勢。

## 四、監控與 SRE：從操作者上移到 AI 安全的架構者

### 4.1 基礎概念仍以 Google SRE 為準（來源）

- SLI 是衡量服務品質的量化指標。
- SLO 是目標值。
- 錯誤預算是允許不達標的空間。
- 監控關注延遲、流量、錯誤、飽和度四個黃金訊號。

Grafana 2025 與 2026 調查都把告警疲勞列為加快事故回應的最大障礙；複雜性與維護成本是可觀測性的首要顧慮；SLO 採用在上升。這些是調查結論，帶有樣本偏差。

### 4.2 AI 帶來的變化（來源）

Google SRE 白皮書說：AI 編碼加速了程式產出，人工程式審查與傳統維運回應跟不上。SRE 核心（SLO、錯誤預算、減重複勞動）仍是標準，但人要從操作者上移到「AI 安全架構者」。重點是定義護欄、整理評估資料與治理智能體。

Google Cloud 部落格（2026-05）介紹 Google SRE 在可靠性設計、異常偵測與告警、事故管理、事故調查、風險洞察上部署智能體的做法。原則包括：傳統自動化已做得好的流程不必換成 AI；智能體要有獨立身分與權限；要能解釋為什麼這麼做；業務連續性計畫要考慮 AI 失效。

Struct（2026）把值班智能體自主度分四級：副駕駛、逐次審批、有邊界自主（僅可逆低風險）、護欄內運行。每一級都要有證據才能升級。它還提出新人培養問題：歷史上訓練初級 SRE 的常規排查，恰恰是智能體最先接手的，因此新人入口要改成「有人帶的例外處理、評估審查、策略編寫」。

Komodor（2026）認為未來 SRE 的關鍵能力在分散式系統功底、智能體監督與兼顧成本的可靠性三者交叉處。

### 4.3 場景：消耗速率告警與智能體權限

現象：靜態閾值告警太多，值班疲勞；有人提議讓智能體自動重啟、自動擴容、自動回滾。

| 現象 | 原因 | 做法 |
|---|---|---|
| 半夜被「錯誤率微升」吵醒，早上看業務無感 | 告警對齊的是機器指標，不是錯誤預算消耗 | 用消耗速率（burn rate）告警：短窗快速燒、長窗慢燒分級 |
| 智能體自動重啟後問題復現且更難查 | 動作可逆性與影響範圍未定義；缺少審計身分 | 先只讀建議；可逆低風險動作才進入有邊界自主；智能體使用獨立身分 |
| 新人不知道從何練起 | 常規工單被智能體吃掉 | 把訓練改成例外處理、評估集審查、執行手冊與策略編寫（Struct 的建議方向） |

### 4.4 階段差異（歸納建議）

| 階段 | 日常能獨立完成什麼 |
|---|---|
| 入門 | Linux、網路、容器基礎；Prometheus／Grafana 與 OpenTelemetry；四個黃金訊號、告警規則、值班與事故流程 |
| 中級 | 為服務定義 SLI／SLO 與錯誤預算；用消耗速率告警降噪；事故指揮與無責複盤；把執行手冊寫成結構化、可執行、帶前置條件與回滾條件的步驟 |
| 專家／負責人 | 設計可靠性架構與發布策略（漸進發布、開關、快速前滾）；為智能體設計權限、影響範圍、評估集與撤銷機制；同時考慮可靠性與成本；向管理層講清風險取捨 |

### 4.5 建議補的能力（建議）

- 工程：分散式系統（重試、背壓、部分失敗）、容量規劃、故障注入、評估框架。
- 業務：把 SLO 對齊使用者體驗與業務結果，而不是只看機器指標。
- AI 邊界：先只讀、只建議，再按證據逐步放開可逆動作；每個動作可審計；智能體身分與人區分。

## 五、三條線的交叉：真正的職涯槓桿在接縫上

### 5.1 大資料 → 可觀測性：資料本身的可靠性

**來源**：一篇 2025 年實踐筆記主張給資料管道定 SLO，例如新鮮度、運行成功率、品質通過率、與源端對帳差異；任務顯示「綠色」不等於資料可靠。

**來源**：Draup 把「資料可靠性、品質與可觀測性」列為資料工程師較難被 AI 替代的能力。

**建議**：做過即時同步的人，天然適合往「資料可靠性工程」走。把鏈路延遲、積壓、重複、遲到做成可量化的 SLI，再接上告警與事故流程。

對 `shop.orders` 同步，一組可操作的 SLI 例子（範例，非行業標準）：

| SLI | 在問什麼 |
|---|---|
| 新鮮度 | 源端最新變更到分析庫可見，延遲是否在約定內 |
| 重複率 | 同一業務鍵在視窗內被重複計數的比例 |
| 遲到比例 | 事件時間遠晚於處理時間的比例 |
| 對帳差異 | 源端與目標在訂單數或金額上的差異是否超過閾值 |

### 5.2 監控／可觀測性 → 大資料：用分析引擎承載遙測

**來源**：Apache Doris 官方的 DOG Stack（Doris、OpenTelemetry、Grafana）用列存與倒排索引儲存、檢索日誌與鏈路，支援日誌、鏈路、指標多表關聯。Doris Summit 2026 提到，智能體可觀測性本質是即時分析，依賴長文本檢索、JSON 過濾與成本聚合。

**建議**：熟悉即時分析庫者，可把日誌、鏈路與業務事件放入同套系統，用單條 SQL 將異常對應訂單。這是大資料背景進入可觀測性較順的一條路。

### 5.3 監控 → 業務可觀測性

**來源**：AWS 策略文章主張從業務結果倒推：先定 KPI，再找負載與遙測來源，定基線與超標動作。

**建議**：做監控的人往業務觀測走，關鍵是補業務口徑：知道一個告警對應哪段業務、影響多少訂單或收入。

### 5.4 新交叉點：觀測 AI 本身

**來源**：OpenTelemetry 已有針對生成式 AI 與智能體的語義約定（智能體會話、工具呼叫、評估結果）。Doris Summit 2026 介紹了基於 OpenTelemetry、建構在 Doris 之上的智能體可觀測與評估平臺。

**建議**：三條線的人都值得關注「AI 系統的可觀測性」：記錄智能體呼叫了什麼、依據什麼、花了多少成本、答案對不對。這同時需要資料工程、遙測與評估能力。

### 5.1 2025–2026 產業證據：為什麼「接縫處」的稀缺性正在擴大（2027-01 核實）

2025 至 2026 年底的四組公開訊號，進一步證實了本文關於「從寫管道／盯告警，上移到語意契約與 AI 治理」的職涯判斷：

- **可觀測性成本與複雜度壓力升高（調查依據／媒體報導）**：Grafana Labs 年度可觀測性調查指出，71% 的組織已同時運作 Prometheus 與 OpenTelemetry（2025-03-26）[31]，而後續調查更凸顯企業導入 AI 協助可觀測性時，最迫切的痛點在於**成本壓力與系統複雜度失控**（BigDATAwire 報導）[32]——單純會「加指標、配看板」的人愈來愈可替代，能決定「該砍掉哪些無效指標並對齊業務結果」的人愈來愈值錢。
- **語意層成為 AI 時代的新基礎設施（官方公告）**：dbt Labs 於 2025 年 12 月以 Apache 2.0 開源 MetricFlow 並串聯 Open Semantic Interchange（OSI）[33]，意味著資料工程師的核心產出正從「一次性的 ETL 腳本」轉向「能同時被 BI 與 AI 代理安全消費的語意契約」。
- **AI 代理治理缺口高達 87%（研究依據）**：Gartner（2026-04-28）指出僅有 **13%** 的組織認為自己具備合適的 AI Agent 治理能力，並於 2026 年 5 月進一步警告「一刀切」治理將導致失敗[34][35]。配合 OWASP Top 10 for Agentic Applications for 2026（2025-12-09）落地[36]，能把 SRE 熔斷、最小權限與資料品質閘門接上 AI 代理的工程師，正站在未來三到五年需求最明確的交叉點上。

## 六、若三條線都關心：一條可執行的優先序（建議）

以下整節都是**建議**，不是來源原文。

1. **先打共同底座：SLO 思維 + 資料口徑 + 分散式系統基礎。** 三條線的資料都把「判斷什麼算可靠、什麼算正確、什麼算重要」列為人的核心價值。
2. **以既有大資料與即時計算經驗為主線。** 若在做 MySQL 到分析庫同步，先做成「可信資料產品」。新鮮度、重複、遲到、對帳皆有告警，口徑有負責人。
3. **第二步接入業務可觀測性。** 在即時資料之上，把業務事件（支付發起、成功、失敗、退款）與技術遙測關聯，做「異常 → 維度定位 → 明細驗證」的排查路徑。
4. **第三步補監控與 SRE 的治理能力。** 包括告警品質、錯誤預算、事故流程，以及智能體的權限、評估與撤銷。這部分適合在前兩步有真實場景後再深入。
5. **持續練習 AI 工具的邊界。** 用 AI 寫程式、寫查詢、做初步排查；把精力放在規格、審查、驗證與沉澱口徑。給 AI 的上下文（指標定義、執行手冊、歷史事故）越清楚，AI 越有用；整理這些上下文本身就是高價值工作。

一句話：**以即時資料與資料可靠性為根，向業務觀測擴展，再用 SRE 的治理方法管住 AI。**

### 取捨與邊界

- 這條優先序適合「已經有即時資料或同步經驗」的人。若你目前只做純基礎設施監控，更自然的入口可能是先把 SLI／SLO 與業務 KPI 對齊，再回頭補資料口徑。
- 「專家」不是頭銜清單。它意味著你能在口徑衝突、錯誤預算耗盡、智能體誤操作之間做取捨，並向非技術方講清楚代價。
- 不要為了「看起來懂 AI」先上自主執行動作。Grafana 調查裡爭議最大的正是這一項；Google SRE 也強調傳統自動化夠用就不必換成 AI。

## 七、本文不宣稱什麼

1. **不宣稱入門／中級／專家是業界標準。** 它們是歸納建議。
2. **不宣稱廠商報告中立。** 方向一致不代表程度精確。
3. **不提供薪資或地區路徑。** 未找到可靠薪資結論；資料以全球與歐美為主。
4. **不把 Doris 5.0 實驗能力當成生產標配。**
5. **不做工具評分榜。** 工具會變；四類判斷與優先序較穩定。

若你只帶走一件事：在 AI 把執行變便宜之後，職涯護城河不是寫得更快，而是能說清楚「這筆資料是什麼意思、何時可信、系統允許多不可靠、以及它傷到了哪段業務」。

## 八、能力階段的驗證方式

前文用入門、中級、專家描述三條線的能力差異。這些分級是歸納建議，不是業界認證標準。若想確認自己或團隊是否真的跨過階段，可用可觀察的產出與演練驗證：

| 方向 | 入門到中級的驗證證據 | 中級到專家的驗證證據 | 不能拿來當證據的事 |
|---|---|---|---|
| 大資料 | 能獨立處理遲到、重複與回灌，並在補數後核對一致 | 能為衝突口徑定義單一事實來源，並說明取捨代價 | 只會寫新管道或套新框架 |
| 業務可觀測性 | 能把一次延遲或錯誤告警對回具體業務影響 | 能在口徑打架時設計對帳指標，讓產品與工程看同一組數 | 儀表板圖表很多，但答不出影響多少訂單 |
| 監控與 SRE | 能依業務設定 SLI／SLO 與消耗速率告警 | 能界定 AI 自動化的權限邊界、回滾與降級條件 | 只是接了 AI 摘要工具，卻沒驗證誤報率 |

驗證時要拿真實事故復盤或預演腳本測試，而不是只看履歷上的工具清單。

## 九、三個常見反例

下面三個反例用來標出容易走偏的方向。它們是工程歸納，不是針對特定公司的個案。

### 9.1 只用指標數量衡量可觀測性

系統接了上千條技術指標，但支付成功率跌十五分鐘時，值班者仍分不清渠道故障、快取失效或資料延遲。問題不在指標不夠多，而在指標沒有對上業務結果與分層邊界。

### 9.2 讓 AI 自動修復，卻沒有權限與回滾邊界

在尚未穩定定義 SLI 與止損條件前，就直接授權智能體執行重啟、擴容或改設定。一旦遇到誤判或級聯故障，自動修復會把事故放大。傳統腳本夠用的動作，不必為了導入 AI 而改成非決定性流程。

### 9.3 追新框架重寫管道，卻沒對齊口徑

團隊花數月更換同步或分析引擎，延遲確實降低，但上下游對「有效訂單」與「成功事件」的定義仍不一致。結果只是更快算出互相打架的數字。

## 十、強反方辯護：往「跨領域接縫」移動聽起來很美，會不會最後變成樣樣通、樣樣鬆的雜家？

站在深耕單一技術領域的專家與大型科技公司職級體系的立場，對「跨大資料、可觀測性與業務監控接縫」這個職涯主張，有三個不容輕視的反駁：

1. **大廠招聘與晉升仍然高度按單一專業豎井（Silo）評核**：面試官考的往往還是硬核的分散式儲存核心、Flink 調優或高併發 SRE 排障；一個自稱「懂一點資料、懂一點監控、又懂一點業務」的候選人，在履歷篩選階段很容易被兩邊同時刷掉。
2. **沒有一根足夠深的技術柱子，「接縫判斷」很容易淪為空談**：如果你從沒親手修過一次真實的資料傾斜或分區雪崩，你所謂的「業務口徑與系統可靠性連通」，在團隊裡其實拿不到技術話語權。
3. **AI 雖然壓縮了中階執行，但對極端深度的底層核心專家（儲存引擎、編譯器、硬體排程）反而提高了槓桿**：走極致專精路線同樣有護城河，不一定要往業務接縫走。

**正面回應**：這個反方非常重要，所以本文在開頭才特別強調「**先以即時資料與資料可靠性為根**」。跨接縫不是放棄深度，而是**「一根深柱子（T 型或 π 型）＋主動延伸到相鄰接縫」**。當你的根基足夠硬，你跨出去解決「技術異常與業務損失脫節」的能力才是稀缺溢價；如果沒有深根就急著談業務影響與 AI 治理，確實會滑向沒有防禦力的通才。

## 十一、留給讀者的幾個問題

1. 把你過去三個月最常做的五件事列出來：如果其中三件在明年能被 AI 工具完成 80%，剩下的兩件裡，哪一件需要你對「業務後果與系統契約」負起具名責任？
2. 你現在說得出公司最核心的一條資料管線，如果延遲兩小時會直接影響哪一筆業務決策或多少營收嗎？如果說不出，你是在維護系統，還是在替一張沒人看的表值班？
3. 在「往底層核心再深挖一層」與「往技術—業務接縫跨出一步」這兩條路之間，你目前所在的組織結構，真正願意替哪一條付薪水？

**延伸思考**：關於 AI 時代人的價值為何不會停留在「當系統的救火隊」，見[電梯不再需要駕駛員之後：AI 時代，人的價值會移向哪裡？](https://d94807974-commits.github.io/posts/after-elevator-operators-human-value-in-ai-era/)；關於更宏觀的個人槓桿與研究證據，見[AI 槓桿與個人價值](https://d94807974-commits.github.io/posts/ai-leverage-personal-value/)。

## 參考

1. CareerGuard，Data Engineers: AI impact report（2026-10 修訂）：https://www.careerguard.ai/reports/data-engineers/pdf
2. Draup，AI Skills Durability: Engineering & Data/ML 2026：https://resources.draup.com/hubfs/Research%20Reports/2026/AI_Skills_Durability_Engineering_Data_ML_2026.pdf
3. dbt Labs，The analytics engineer in 2026（2026-06）：https://www.getdbt.com/blog/the-analytics-engineer-in-2026-system-designer-governance-owner-ai-context-provider
4. DataExpert（Zach Wilson），The 2026 AI Data Engineer Roadmap（2026-02）：https://blog.dataexpert.io/p/the-2026-ai-data-engineer-roadmap
5. Datadog，Data Engineering in the Age of AI：https://www.datadoghq.com/resources/ai-age-data-engineering-market-survey/
6. WEF，Future of Jobs Report 2025：https://www.weforum.org/publications/the-future-of-jobs-report-2025/in-full/2-jobs-outlook/
7. Apache Doris，Doris Summit 2026 Recap（2026-11）：https://doris.apache.org/blog/doris-summit-2026-recap/
8. Apache Doris，Incremental Computing in Apache Doris 5.0（2026-10）：https://doris.apache.org/blog/apache-doris-5-incremental-computing/
9. Apache Doris，DOG Stack：https://doris.apache.org/docs/4.x/observability/dogstack/overview/
10. IBM，What Is Business Observability?（2025-12）：https://www.ibm.com/think/insights/business-observability
11. AWS Well-Architected，Develop application telemetry：https://docs.aws.amazon.com/wellarchitected/latest/framework/ops01-bp01.html
12. AWS，How to develop an Observability strategy – Part 2（2022）：https://aws.amazon.com/blogs/mt/how-to-develop-an-observability-strategy/
13. Splunk，Business Context Is the Key to Customer-Centric Visibility（2025-12）：https://www.splunk.com/en_us/blog/leadership/business-context-is-the-key-to-customer-centric-visibility.html
14. Dynatrace，Business process observability（2025-02）：https://www.dynatrace.com/news/blog/business-process-observability-an-it-solution-to-a-business-challenge/
15. CNCF，Code-level telemetry instrumentation（2025-11）：https://www.cncf.io/blog/2025/11/07/code-level-telemetry-instrumentation-from-oh-hell-no-to-worth-it/
16. VMblog，Bringing Business and Engineering Data Together Under OpenTelemetry（2025-10）：https://vmblog.com/bylines/bringing-business-and-engineering-data-together-under-one-big-opentelemetry-roof/
17. Grafana Labs，Observability Survey 2026 新聞稿與 AI 分析：https://grafana.com/press/2026/03/18/grafana-labs-4th-annual-observability-survey-reveals-a-field-at-a-crossroads-ai-economics-complexity-and-the-enduring-power-of-open-source/ 、https://grafana.com/blog/observability-survey-AI-2026/
18. Grafana Labs，Observability Survey 2025 takeaways：https://grafana.com/blog/observability-survey-takeaways/
19. Data Workers，Why Text-to-SQL Fails Without a Semantic Layer（2026-11）：https://dataworkers.io/resources/text-to-sql-semantic-layer-tools/
20. Google SRE，AI engineering for reliable operations：https://sre.google/resources/practices-and-processes/ai-engineering-reliable-operations/
21. Google Cloud Blog，Google SRE agentic AI operations（2026-05）：https://cloud.google.com/blog/products/devops-sre/how-google-sre-is-using-agentic-ai-to-improve-operations/
22. Struct，How AI Agents Will Change the SRE On-Call Role（2026）：https://struct.ai/articles/ai-agents-transform-sre-oncall/
23. Komodor，How The SRE Role Is Changing In The Age Of Agentic AI（2026-05）：https://komodor.com/learn/how-the-sre-role-is-changing-in-the-age-of-agentic-ai/
24. PagerDuty Engineering，The SRE Agent Playbook：https://www.pagerduty.com/eng/the-sre-agent-playbook/
25. Google SRE Book，Service Level Objectives / Monitoring Distributed Systems：https://sre.google/sre-book/service-level-objectives/ 、https://sre.google/sre-book/monitoring-distributed-systems/
26. 資料管道 SLO 實踐筆記（2025-04）：https://atabak.net/cloud/2025/04/28/data-pipelines-need-slos.html
27. Citi，SRE Observability Specialist 招聘（2026-10）：https://jobs.citi.com/job/pune/sre-observability-specialist-vice-president/287/102161064384
28. OpenTelemetry GenAI 語義約定：https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md
- [31] Grafana Labs，The state of observability in 2025（2025-03-26）：<https://grafana.com/blog/observability-survey-takeaways/>
- [32] BigDATAwire，Grafana Labs Survey Highlights AI Adoption, Cost Pressures, and Complexity in Observability：<https://www.hpcwire.com/bigdatawire/this-just-in/grafana-labs-survey-highlights-ai-adoption-cost-pressures-and-complexity-in-observability/>
- [33] dbt Labs 官方部落格，Announcing open source MetricFlow（2025-12-18）：<https://www.getdbt.com/blog/open-source-metricflow-governed-metrics>
- [34] Gartner 新聞稿，Gartner Identifies Six Steps to Manage AI Agent Sprawl（2026-04-28）：<https://www.gartner.com/en/newsroom/press-releases/2026-04-28-gartner-identifies-six-steps-to-manage-artificial-intelligence-agent-sprawl>
- [35] Gartner 新聞稿，Applying Uniform Governance Across AI Agents Will Lead to Enterprise AI Agent Failure（2026-05-26）：<https://www.gartner.com/en/newsroom/press-releases/2026-05-26-gartner-says-applying-uniform-governance-across-ai-agents-will-lead-to-enterprise-ai-agent-failure>
- [36] OWASP GenAI Security Project，OWASP Top 10 for Agentic Applications for 2026（2025-12-09）：<https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/>

