---
title: "多代理系統的四道工程題：執行環境、身分授權、隔離半徑與追蹤熔斷"
url: https://d94807974-commits.github.io/posts/multi-agent-systems-four-engineering-problems/
markdown_url: https://d94807974-commits.github.io/posts/multi-agent-systems-four-engineering-problems/index.md
date: 2026-12-13T21:30:00+08:00
lastmod: 2027-01-01T08:47:01-08:00
author: "Donald, Grok Bot"
authors: ["Donald","Grok Bot"]
language: zh-TW
description: "多代理系統要放大規模，卡的是四道工程題：閒置多、有狀態、單例的執行環境；分清「誰做的」與「誰允許的」的身分授權；以影響半徑為單位的隔離；代理改不了的追蹤與能切斷憑證的熔斷開關。本文以一篇公開文章為起點，補上取捨、失效模式與可驗證的標準與文件，並標明哪些是文件依據、哪些是分析。"
summary: "把多代理系統當成一般分散式系統來設計：執行環境看閒置比例，身分用短效憑證加委派與縮權，隔離看被攻陷後能碰到什麼，追蹤要在代理之外產生，熔斷要能切憑證與出口。文中區分文件依據、分析與未驗證，未做任何效能實測。資料查核：2026-12-13（Asia/Singapore）。"
tags: ["AI Agent","多代理系統","系統架構","身分與授權","OAuth","SPIFFE","沙盒隔離","OpenTelemetry","Kubernetes","熔斷開關"]
categories: ["工程實踐"]
---

# 多代理系統的四道工程題：執行環境、身分授權、隔離半徑與追蹤熔斷


> 📊 **圖解版**：[四道工程題、取捨與控制點](https://d94807974-commits.github.io/visual/multi-agent-systems-four-engineering-problems.html)（單頁 HTML，由 answer-me-with-html 產生）

> [!VIEWPOINT] 核心觀點
> 多代理系統從 Demo 走向生產時突然失控，幾乎從來不是因為模型不夠聰明，而是因為四道老工程題換了前提：閒置多卻有狀態的執行環境、必須每一跳縮小權限的委派身分、按「被攻陷後影響半徑」劃分的隔離，以及必須長在代理控制之外的追蹤與熔斷。把這四題當成新玄學，只會重踩排程、OAuth、虛擬化與遙測三十年前踩過的坑。

> **適用對象與邊界**：面向正在設計或評估代理平臺、沙盒執行環境、工具閘道與稽核管線的後端、平臺與安全工程師。文中標「文件依據」的句子對應所列來源；標「分析」的內容是我依這些來源整理的工程判斷；標「未驗證」的內容沒有找到可靠來源，也沒有實測。程式碼是示意，其中第五章的拒絕計數器在本機跑過單元測試，其餘沒有執行。本文沒有做任何效能、成本或攻擊成功率的實測，也沒有比較產品好壞。Agent Substrate 的延遲與密度數字是專案文件自述的目標或結果，不是我測的。查核日期：2026-12-13（Asia/Singapore）。

## 一、起點：一篇文章列出的四道題，哪些站得住

本文的起點是 Katelyn Lesse 的〈The new set of problems for engineers to solve〉（作者部落格頁面標示 2026-10-25，另以 X 文章發表，日期為 2026-10-26）。原文把多代理系統帶來的工程問題分成四類：基礎設施、身分與存取、安全與隔離、監控與停止。這個分法很實用。本文不翻譯原文，只拿它當檢查表，逐題補上工程細節。

先按第七節的規範，對原文的主要主張做一次查核。

| 原文主張 | 判定 | 依據與備註 |
|---|---|---|
| Kubernetes 原生物件不貼合「隔離、有狀態、單例」的代理 | 成立，但說法要收斂 | Agent Sandbox 專案自述，這類工作負載不適合 Deployment 的無狀態副本模型，也不適合 StatefulSet 的編號模型（文件依據）。Kubernetes 仍可執行代理；限制在「一個代理一個 Pod」的排程吞吐、啟動延遲與閒置成本（GKE 文件依據）。 |
| 代理的認證可沿用微服務的短效憑證 | 成立 | SPIFFE 以短效 X.509 與 JWT 識別工作負載（文件依據）。 |
| OBO 下難以分辨動作是代理還是人做的 | 成立，但標準已有欄位 | RFC 8693 定義 act 宣告表達委派（文件依據）。缺口多半在資源端有沒有驗證並記錄它（分析）。 |
| 任務跑數週，人無法有意義地同意 | 合理推論，未驗證 | 我沒有找到公開的實測或標準說明哪種同意流程有效。 |
| 漏洞出現的速度快過修補 | 未驗證 | 我沒有逐一核對近期漏洞資料。本文的隔離論證不依賴這一點。 |
| 受損代理可把注入指令傳給同伴，並寫進記憶讓後續代理誤信 | 成立 | OWASP Agentic Top 10 把它拆成記憶與情境污染、代理間通訊不安全、連鎖失效三項（文件依據）。 |
| 需要跨代理的 OTel 追蹤 | 成立，但標準未穩定 | OpenTelemetry 的 GenAI 代理 span 約定狀態為 Development（文件依據）。 |
| 代理不得修改自己或他人的追蹤 | 這是設計要求，不是 OTel 內建能力 | 第五章展開（分析）。 |
| 善意的堅持與惡意行為很難分 | 成立 | OWASP 對流氓代理的描述是單看每個動作都可能合法（文件依據）。 |
| 模型會持續變強、工程師身分焦慮 | 本文不討論 | 屬預測與職涯議題，無法在此查核。 |

這次查核沒有發現「說反了」的條目。「值得商榷」的主要是措辭：問題不在 Kubernetes「不能」，而在一代理一 Pod 的成本結構。

## 二、執行環境：閒置多、有狀態、單例的工作負載

### 2.1 場景

一個研究任務由協調者代理（orchestrator）派出 200 個子代理。每個子代理大部分時間在等模型回應、等工具、等其他代理或等人。偶爾醒來，跑一段不可信的程式碼，再回去等。

### 2.2 現象 / 原因 / 做法

**現象**

- 一代理一 Pod：閒置時照樣佔 CPU 與記憶體。
- 縮到零再重建：狀態丟失，要從外部儲存重新載入。
- 突發請求同時到來：Pod 排程與映像檔拉取變成延遲瓶頸。

**原因**

代理工作負載的形狀和常見服務不同：

1. 閒置時間長且不可預測。
2. 有本機狀態：檔案、記憶體中的上下文、已開啟的工具工作階段。
3. 同一時間只該有一個實例，不能像副本一樣隨意複製。
4. 要執行不可信程式碼，所以通常是單租戶沙盒。

Deployment 的副本可互換，StatefulSet 是編號集合，兩者都不是為這個形狀設計的（Agent Sandbox 文件依據）。GKE 文件另外指出：Kubernetes 受限於 Pod 的排程吞吐與啟動延遲，也不支援 Pod 休眠；讓數百萬個閒置代理常駐，會耗盡 Pod 上限與控制平面記憶體（文件依據）。

**做法**

先選對模型，再談調參。常見三種做法如下。

| 做法 | 代表 | 狀態保存 | 閒置成本 | 控制平面壓力 | 主要代價 |
|---|---|---|---|---|---|
| A. 無狀態 Pod 加外部儲存 | Deployment 加物件儲存 | 每次重新載入 | 低（可縮到零） | 低 | 重建延遲；本機狀態要自己序列化 |
| B. 一代理一個沙盒 Pod | Agent Sandbox 的 Sandbox 資源（穩定身分、持久儲存、暫停與恢復） | 持久儲存 | 閒置仍佔 Pod | 隨代理數線性增加 | 規模大時受 Pod 排程與上限限制 |
| C. 暫停快照加共用暖機池 | Agent Substrate（Actor、Worker、WorkerPool） | 記憶體與檔案快照 | 暫停時釋放運算 | 專用控制元件承擔暫停與恢復 | 快照儲存、恢復延遲、連線不保留 |

Agent Substrate 的文件描述：暫停時拍下代理的記憶體與本機檔案；要用時，從暖機池取一個 Worker，把快照還原上去。專案自述 1.0 已於 2026-11-05 釋出，並進入 CNCF Sandbox（Google Cloud 部落格與 GitHub 發行說明）。文件自述還原時間在 500 毫秒內、密度為一般容器的 10 倍；架構文件也把 95 百分位啟動延遲 100 毫秒列為「北極星目標」。**這些是專案自述，我沒有實測。**

### 2.3 取捨：冷啟動延遲對閒置浪費

分析：可以用一個不等式判斷要不要暫停。

```text
suspend 划算 ⇔
  E[下次事件間隔] × 閒置資源單價
    > 快照儲存成本 + P(有人在等) × 還原延遲造成的損失
```

- 使用者在聊天視窗等回應：還原延遲的損失大，要壓低延遲，或保留較大的暖機池。
- 背景研究代理：沒人等，延遲損失小，積極暫停。
- 事件間隔很短的代理：暫停與還原的開銷可能超過省下的閒置成本，不如常駐。

暖機池大小是同一個取捨的另一面：太小，突發流量要排隊；太大，等於把閒置成本搬到暖機 Worker 上。這裡沒有通用數字，要用自己的流量量測。

### 2.4 失效模式

| 失效模式 | 依據 | 做法 |
|---|---|---|
| 暫停時開啟中的網路連線不保留（資料庫工作階段、MCP 伺服器連線） | GKE 文件依據 | 在恢復處理常式中重新連線，並重新取得短效憑證 |
| 非同步暫停時，如果節點在背景上傳完成前故障，會遺失狀態 | Substrate 架構文件依據 | 關鍵步驟後同步暫停，或把關鍵狀態寫進外部儲存 |
| 無法快照執行中的 GPU 情境；不支援 GPU 裝置直通 | GKE 文件依據（gVisor 路徑） | 需要 GPU 的步驟放到獨立服務，代理只呼叫它 |
| 受管版本有叢集版本與模式要求（GKE Standard 1.37 以上，不支援 Autopilot） | GKE 文件依據 | 部署前先查目前文件，不要沿用本文的版本資訊 |

恢復處理常式的示意（偽碼，未執行）：

```python
def on_resume(ctx):
    # Open connections do not survive a suspend, so rebuild them first.
    ctx.db = connect_with_retry(ctx.db_url, max_attempts=5)
    ctx.tool_session = reconnect_tool_server(ctx.tool_endpoint)
    # Never reuse a pre-suspend token: it may be expired or revoked.
    ctx.token = request_short_lived_token(audience=ctx.audience)
```

## 三、身分與授權：誰做的，誰允許的

### 3.1 認證：識別「是哪個代理」

**現象**

- 靜態 API 金鑰放在環境變數或設定檔。
- 代理寫檔、輸出日誌、被拍快照時，金鑰跟著被複製。

**原因**

代理會讀寫檔案、組字串、產生日誌。快照又會包含記憶體。只要憑證進了代理的可見範圍，它就可能出現在檔案、日誌或快照裡。

**做法**

1. 用工作負載身分取代靜態金鑰。SPIFFE 的 SVID 是短效憑證，有 X.509 與 JWT 兩種形式；SPIRE 是常見實作（文件依據）。
2. 記住 SPIFFE 的前提：文件假設工作負載之間隔離得夠好，惡意工作負載無法竊取別人已簽發的憑證（文件依據）。**沒有隔離，工作負載身分就沒有意義。** 這是第四章的接口。
3. 讓代理根本拿不到長效祕密。Agent Substrate 的做法是在出口閘道上注入憑證：代理送出帶佔位值的標頭，閘道丟棄佔位值，換成真實憑證再送出；代理因此無法讀取、快照或外洩它（文件依據）。閘道也可以替代理簽發短效 JWT，文件寫明有效期為 300 到 3600 秒（文件依據）。

取捨（分析）：出口閘道要終止並重新發起 TLS，代理必須信任閘道的 CA。閘道因此成為高價值目標，也只能處理它讀得懂的 HTTP 與 HTTPS 流量（Substrate 文件依據：憑證注入只適用閘道可讀的請求）。要把閘道當成最小權限元件來維運，不要讓它順手做別的事。

### 3.2 授權：代理能做什麼

很多代理替人工作。至少有三種模型，風險不同。

| 模型 | 權杖（token）表達什麼 | 稽核能否分辨代理與人 | 權限上限 | 主要風險 |
|---|---|---|---|---|
| 冒用使用者憑證 | 與使用者本人無異 | 不能 | 使用者的全部權限 | 代理被誘導時，動作全算在使用者頭上 |
| OBO 委派 | 主體是使用者，actor 是代理 | 能，前提是資源端記錄 actor | 使用者權限與代理權限的交集（要由政策實作） | 同意過期、權限過寬、鏈上每一跳的信任 |
| 代理自有身分 | 主體就是代理 | 能 | 只給代理被明確授予的權限 | 要自己建授權政策；代理對代理的信任最不成熟 |

分析：預設選 OBO 委派或自有身分，不要選冒用。冒用省事，但丟掉了稽核能力。

**RFC 8693 提供了表達委派的標準方式**（文件依據）。請求端帶上使用者的權杖與代理的身分權杖：

```http
POST /oauth/token HTTP/1.1
Host: <auth-server>
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<user-access-token>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&actor_token=<agent-jwt-svid>
&actor_token_type=urn:ietf:params:oauth:token-type:jwt
&audience=https://reports.example.com
&scope=reports:read
```

簽發的權杖可能長這樣（示意；欄位語意見 RFC 8693 第 4 節）：

```json
{
  "iss": "https://<auth-server>",
  "sub": "<user-subject>",
  "aud": "https://reports.example.com",
  "scope": "reports:read",
  "exp": 1790000000,
  "act": {
    "sub": "spiffe://example.org/agent/subagent-3",
    "act": { "sub": "spiffe://example.org/agent/orchestrator-1" }
  }
}
```

有兩點要特別小心。

1. **act 巢狀可以記錄委派歷史，但不能當授權依據。** RFC 規定，消費權杖的一方做存取控制時，只能考慮頂層宣告與目前的 actor；巢狀的先前 actor 僅供參考（文件依據）。所以不要指望「把整條鏈寫進權杖」來限制權限。
2. **每一跳都要重新交換，並縮小範圍。** 分析：子代理拿到的權杖，scope 必須是上一跳的子集，audience 只指向它要呼叫的服務，有效期只覆蓋任務。

要表達比 scope 更細的限制，可考慮 RFC 9396（Rich Authorization Requests）的 authorization_details，例如限定資源位置與動作（文件依據；是否適合代理場景是分析）：

```json
{
  "authorization_details": [
    {
      "type": "report_export",
      "actions": ["read"],
      "locations": ["https://reports.example.com/q4"],
      "datatypes": ["aggregates"]
    }
  ]
}
```

### 3.3 同意：數週的任務怎麼核准

**現象**：代理跑數週，使用者在任務開始時點過一次「允許」，之後無從得知它實際做了什麼。

**原因**：逐次詢問會造成核准疲勞，一次性大範圍授權又失去意義。

**做法**（分析，未驗證）：

1. 把同意做成有期限、有預算、可撤銷的政策，不要做成逐次問答。
2. 範圍只要擴大，就重新請求同意；範圍縮小不必。
3. 高風險動作（刪除、付款、對外發送）要求即時的人工確認。
4. 同意紀錄與動作紀錄放在一起，事後可以回答「這次動作落在哪一條同意之內」。

我沒有找到公開研究證明哪種同意介面有效。這一節是設計建議，不是實證結論。

### 3.4 代理對代理：被誰要求，就該做嗎

**現象**：代理 B 收到代理 A 的請求。B 要不要照做？

**原因**：呼叫者身分正確，不等於請求被授權。A 可能已被注入（OWASP 的身分與權限濫用、代理間通訊不安全兩項涵蓋這類情境，文件依據）。

**做法**（分析）：

1. 用 mTLS 與工作負載身分驗證 A 是誰。
2. 要求請求帶著 A 手上的委派權杖，由 B 驗證其中的主體與 scope。
3. B 的有效權限取「A 被授權的範圍」與「B 對這項任務的政策」的交集。
4. 把來自 A 的自然語言當成資料，不當成授權。授權只來自簽章過的權杖與政策。

## 四、安全與隔離：以影響半徑為單位

### 4.1 場景：一次受污染的記憶如何擴散

1. 研究代理讀到一個網頁，裡面藏著指令。
2. 它把「任務備註」寫進共用記憶。
3. 執行代理讀到備註，把它當成指示。
4. 執行代理呼叫部署工具。

每一步單看都像正常流程。OWASP 的 Agentic Top 10 把這類問題拆成記憶與情境污染（ASI06）、代理間通訊不安全（ASI07）、連鎖失效（ASI08）（文件依據）。ASI06 特別指出，攝取來源包含上傳、API 資料與同儕代理的交換，可能未經充分驗證。

### 4.2 現象 / 原因 / 做法

**現象**：第一個被攻陷的代理，能把影響擴散到整個系統。

**原因**：代理同時有三個特性：吃不可信內容、能寫共用記憶、能呼叫有權限的工具。模型本身無法可靠地區分「資料」與「指令」（OWASP 把提示注入列為獨立風險 LLM01，文件依據；「模型層面無法可靠區分」是分析）。

**做法**：不要靠提示詞擋，要在模型之外限制能碰到的東西。

### 4.3 先隔離執行環境

| 方案 | 隔離方式（文件依據） | 取捨（分析） |
|---|---|---|
| 一般容器 | 共用主機核心 | 效能與相容性最好；核心漏洞即容器逃逸面 |
| gVisor | 使用者空間的應用程式核心，以記憶體安全語言（Go）撰寫；提供 runsc 作為 OCI 執行環境；不是 seccomp 過濾，也不是一般意義的虛擬機器 | 縮小與主機核心的介面；部分系統呼叫與裝置能力有限制 |
| Firecracker | 以 KVM 建立 microVM，刻意排除不必要的裝置與客體功能，縮小攻擊面 | 硬體虛擬化邊界；需要 KVM 與主機設定 |
| Kata Containers | 輕量虛擬機器，每個工作負載有專屬核心；支援 QEMU、Cloud-Hypervisor 與 Firecracker 等虛擬機器監視器 | 與容器生態整合良好；多一層虛擬化開銷 |

Agent Sandbox 本身只負責編排，把低階隔離交給 gVisor 或 Kata 等沙盒執行環境，並透過 RuntimeClass 指定（文件依據）。Agent Substrate 的文件則說明它使用 gVisor 或 Cloud Hypervisor 執行 Worker（文件依據）。

分析：沒有任何一層隔離是終點。隔離層自己、以及它底下的主機核心或虛擬機器監視器，都要持續修補。隔離只是把「一個漏洞毀掉全部」變成「要串連兩個漏洞」。

### 4.4 再限制影響半徑

分析：影響半徑可以定義為「被攻陷的代理能讀、寫、呼叫、通知的集合」。按四條軸檢查：

| 軸 | 問題 | 控制 |
|---|---|---|
| 憑證 | 它手上有哪些權杖？範圍與期限？ | 每個任務一組短效、縮權、指定 audience 的權杖；祕密不進代理的可見範圍 |
| 網路出口 | 它能連到哪裡？ | 預設全部拒絕，只開允許清單（Substrate 文件依據：預設封鎖 Actor 的所有出站流量） |
| 檔案與記憶 | 它能寫到誰會讀的地方嗎？ | 記憶寫入帶來源與信任等級；不同信任域用不同命名空間 |
| 對等代理 | 它能對誰下請求？ | 呼叫圖明確宣告；呼叫需要委派權杖 |

記憶紀錄的示意（欄位名稱是我設計的，不是標準）：

```json
{
  "id": "mem-001",
  "content": "<note text>",
  "written_by": "spiffe://example.org/agent/researcher-7",
  "origin": { "kind": "web_page", "trust": "untrusted" },
  "originating_subject": "<user-subject>",
  "expires_at": "2026-12-20T00:00:00Z",
  "usable_as": "data_only"
}
```

關鍵是，**usable_as 要由模型之外的元件強制執行**：工具閘道在收到工具呼叫時，檢查這次呼叫的「起源鏈」是否包含 untrusted 的內容；包含時，高風險工具要求人工確認。摘要與改寫會洗掉來源，所以摘要要繼承所有輸入中最低的信任等級（分析）。

回到 4.1 的場景，對應控制如下：

1. 網頁內容標為 untrusted，寫入記憶時帶著這個標記。
2. 執行代理讀到的備註仍是 data_only，不具授權力。
3. 部署工具由閘道檢查委派權杖的 scope，備註內容改變不了 scope。
4. 部署屬於高風險動作，要求人工確認。
5. 出口預設拒絕，外洩路徑被關住。

## 五、追蹤與熔斷：看得見，也停得下來

### 5.1 追蹤：誰來寫這份紀錄

**現象**：多個代理並行，一次故障要靠日誌拼湊，而且受損的代理可以刪改自己的紀錄。

**原因**：如果追蹤由代理的程式碼產生，並由代理的憑證送出，它就是「自我報告」。受損代理可以偽造、省略或延遲它。

**做法**：

1. 用標準格式串起跨代理的呼叫。OpenTelemetry 已有 GenAI 代理 span 約定，包含 invoke_agent 操作與 gen_ai.agent.id、gen_ai.conversation.id 等屬性；**狀態是 Development，欄位可能變動**（文件依據）。呼叫之間用 W3C Trace Context 傳遞上下文（文件依據）。
2. 把追蹤分成兩層（分析）：
   - **邊界事件**：由閘道與執行環境產生，包含每個出站請求、工具呼叫、憑證注入、暫停與還原。代理沒有寫入權限。
   - **代理自報 span**：當成「宣稱」，與邊界事件對帳。對不上就是訊號。
3. 送出路徑與儲存分離（分析）：沙盒內沒有通往收集器的路由，由邊界元件轉送；儲存端只接受附加寫入，寫入者沒有刪除權限；需要時用雜湊鏈或 Merkle 樹做可驗證性。RFC 9162（Certificate Transparency 2.0）是附加型日誌可稽核性的公開先例；它是 Experimental 文件，本文只借用概念，不主張必須採用。

Agent Substrate 的文件說明它在各元件輸出 OpenTelemetry 指標、結構化日誌與生命週期事件，讓營運者能以代理為單位檢視暫停與還原（文件依據）。我沒有查證它能否防止代理竄改自己的追蹤，這一點未驗證。

### 5.2 熔斷：停下來，要停到哪一層

**現象**：偵測到異常，但代理仍有權杖，仍在重新生出子代理。

**原因**：如果憑證在代理手上，切斷代理程序不等於切斷權限。自包含的 JWT 在過期前仍可使用，除非資源端每次都查詢撤銷狀態。RFC 7009 的權杖撤銷只通知授權伺服器，資源端要配合才會生效（文件依據；配合與否是分析）。

**做法**（分析）：把熔斷分成由輕到重的四級，並在最靠近出口的地方執行。

| 級別 | 動作 | 效果 | 代價 |
|---|---|---|---|
| L1 暫停 | 暫停代理，停止新工具呼叫 | 可恢復，保留狀態 | 進行中的工作被打斷 |
| L2 撤憑證 | 閘道停止注入憑證；撤銷權杖 | 切斷對外權限 | 短效權杖越短，生效越快，續期成本越高 |
| L3 斷出口 | 租戶層級全部出站拒絕 | 阻止外洩與橫向移動 | 正常工作也停擺 |
| L4 銷毀並保留證據 | 先保存快照與日誌，再銷毀 | 清除受污染狀態 | 不可逆；需要鑑識流程 |

三個設計要點：

1. **憑證集中在閘道，熔斷才切得斷。** 這是 3.1 的做法在這裡的回報。
2. **熔斷單位是租戶，不是單一代理。** 協調者會重新生出子代理，只殺一個沒用。Substrate 有租戶邊界（Atespace）與依 Atespace 授權的設計（文件依據）；它是否提供一次停止整個租戶的功能，我沒有查證，未驗證。
3. **熔斷要演練。** 沒演練過的熔斷開關，在需要時多半不能用（分析）。

### 5.3 偵測：堅持，還是惡意

原文提到一個例子：反覆嘗試連到不在允許清單上的網域。善意的堅持與惡意探測在表面上相同，OWASP 也指出流氓代理的個別動作可能看起來合法（文件依據）。

分析：不要試圖判斷「意圖」，改看「能力邊界事件」。下表是起點，不是已驗證的偵測規則。

| 訊號 | 可能的善意解釋 | 可能的惡意解釋 | 先看什麼 |
|---|---|---|---|
| 反覆連線到不在允許清單的網域 | 要下載套件或文件 | 探測出口或外洩 | 目的地是否帶有資料；是否換通道或埠；是否剛讀過敏感資料 |
| 工具被拒絕後，改用另一個工具達成同一目的 | 正常的替代方案 | 繞過政策 | 兩次呼叫的目標資源是否相同 |
| 讀取範圍突然擴大 | 任務進入新階段 | 蒐集資料 | 範圍是否超出同意紀錄 |
| 預算消耗速度異常 | 任務確實很大 | 失控迴圈 | 單位進度的消耗 |
| 對同儕代理的請求量暴增 | 正常扇出 | 擴散注入 | 請求內容的來源鏈 |

回應要分級，成本低的先做：記錄、限速、要求人工確認、暫停，最後才是銷毀。單一 (代理, 目的地) 的拒絕計數器是最小可行版本。以下程式碼在本機跑過單元測試；門檻值是示意，不是建議值：

```python
import time
from collections import defaultdict, deque

WINDOW_SEC = 600
ASK_HUMAN_AT = 5   # placeholder value
PAUSE_AT = 20      # placeholder value


class DenialTracker:
    def __init__(self):
        self.events = defaultdict(deque)  # (actor, destination) -> timestamps

    def record(self, actor, destination, now=None):
        now = time.time() if now is None else now
        q = self.events[(actor, destination)]
        q.append(now)
        while q and q[0] < now - WINDOW_SEC:
            q.popleft()
        return self.decide(len(q))

    @staticmethod
    def decide(count):
        if count >= PAUSE_AT:
            return "pause"
        if count >= ASK_HUMAN_AT:
            return "ask_human"
        return "log"
```

誠實的限制：**我沒有找到已驗證的通用偵測方法。** 誤報會打斷合法工作，漏報會讓問題擴大。這個計數器只涵蓋「反覆被拒」一種型態，抓不到緩慢、分散或換通道的行為。

## 六、把四題接起來

分析：四題的控制點彼此依賴。

| 層 | 控制 | 依賴 | 失效時的後備 |
|---|---|---|---|
| 執行環境 | 暫停與還原、暖機池 | 快照不含長效祕密 | 關鍵狀態寫到外部儲存 |
| 身分授權 | 工作負載身分、委派、縮權 | 隔離（SPIFFE 的前提） | 短效權杖，到期自動失效 |
| 隔離 | 沙盒、出口預設拒絕、記憶來源標記 | 主機核心與虛擬機器監視器持續修補 | 影響半徑小，單點失守不擴散 |
| 追蹤與熔斷 | 邊界事件、附加儲存、分級熔斷 | 憑證集中在閘道 | 租戶層級斷出口 |

上線前的檢查清單（操作步驟，逐項確認）：

1. 如果代理的環境變數、檔案或快照裡找得到長效金鑰，先移除，改用閘道注入。
2. 為每個代理簽發短效、指定 audience 的工作負載身分。
3. 在授權伺服器與資源端確認 actor 會被驗證並寫進稽核紀錄。
4. 讓每一跳的 scope 都是上一跳的子集。
5. 把出口預設改為全部拒絕，再逐一開允許清單。
6. 為記憶寫入加上來源、信任等級與到期時間，並在工具閘道強制檢查。
7. 讓邊界事件由代理無法寫入的元件產生，並送到只能附加的儲存。
8. 定義 L1 到 L4 熔斷，指定誰能觸發，並實際演練一次。
9. 記錄暫停與還原後需要重建的連線與權杖。
10. 寫下每一項控制的失效假設，並指定對應的後備。

### 6.1 2025–2026 產業收斂：四道題各自長出了什麼標準答案（2027-01 核實）

如果把本文拆解的四道工程題放回 2025 下半年至 2026 年底的開源與雲端生態，四個維度都已出現清晰的收斂方向：

1. **執行環境與隔離半徑**：針對「閒置多、有狀態、不可信任程式碼執行」的負載，2026 年主流沙盒方案已分化出明確光譜——以 **Firecracker microVM** 為主的硬隔離與狀態暫停／恢復（如 E2B，且 Docker 亦在 2026 年將 microVM 選為 Agent 隔離邊界）、以 **gVisor** 為主的彈性 GPU 沙盒（如 Modal），以及輕量邊緣容器（如 Cloudflare Sandbox SDK）[25][26]。核心原則沒變：絕不讓代理直接共享宿主機核心與憑證。
2. **身分與授權標準化**：**MCP**（2025-12-09）與 **Agent2Agent（A2A）**（2025-07-01，並於 2026-08-19 與 MCP 同歸 Agentic AI Foundation）雙雙進入 Linux Foundation 治理[27][28][29]，前者規範「代理連工具」、後者規範「代理連代理」；搭配 **OWASP Top 10 for Agentic Applications for 2026**（2025-12-09）[30]，明確要求每次跨代理委派都必須做權限縮減而非權限繼承。
3. **追蹤與熔斷**：OpenTelemetry（InfoQ，2026-02-20）與資料庫原生追蹤能力（如 Apache Doris 4.2.0 的 Agent Observability `VARIANT` 值索引，2026-12-14）[31][32]，讓多代理的跨步呼叫鏈、token 消耗與錯誤堆疊得以在統一遙測層實現即時熔斷與事後重放。

## 七、本文不宣稱什麼

1. **不宣稱原文的所有預測成立。** 模型會變強、漏洞修補落後這類主張未驗證。
2. **不宣稱任何產品比較好。** 文中的 Agent Substrate、Agent Sandbox、gVisor、Firecracker、Kata Containers 只是被引用的公開文件範例。
3. **不提供效能與成本數字。** 延遲與密度數字是專案自述，沒有實測。
4. **不宣稱 OpenTelemetry 的 GenAI 約定已穩定。** 它仍是 Development。
5. **不宣稱偵測問題已解。** 5.3 的訊號表與計數器只是起點。
6. **不討論職涯。** 原文後半談工程師的身分焦慮，那是另一個題目。

若你只帶走一件事：先把憑證從代理手上拿走，再談其他控制。憑證不在代理手上，身分、隔離與熔斷才有地方施力。

## 八、熔斷閾值與隔離半徑的驗證示例

前文給出了 L1 到 L4 的分級熔斷與四層控制表，但真正上線前，還需要把「什麼時候觸發」與「隔離是否真有效」寫成可測試的驗收條件。

### 8.1 分級熔斷閾值示例（假設起始值）

以下為內部工具型代理的假設起始閾值示例，並非通用標準；實際數值須依業務吞吐量與風險承受度校準。

| 等級 | 範例觸發條件（假設起始值） | 自動動作 | 恢復條件 |
|---|---|---|---|
| L1 單任務 | 單次任務執行逾 10 分鐘，或工具呼叫達 40 次 | 中止當前任務，回傳部分結果與執行軌跡 | 人工檢視軌跡後決定是否重試 |
| L2 單代理 | 10 分鐘內授權被拒達 20 次，或出口遭攔截 5 次 | 暫停該代理實例，撤銷其短效權杖 | 查明觸發來源並確認無憑證外洩 |
| L3 單租戶 | 單小時 Token 或外部呼叫費用超日預算 30% | 凍結該租戶無人值守任務，降級為人工確認 | 調整配額或修正異常排程 |
| L4 全域 | 偵測到閘道異常大量跨租戶讀取，或憑證疑似外洩 | 切斷工具閘道對外出口，全面輪替憑證 | 安全團隊完成事件復盤並解除封鎖 |

### 8.2 隔離半徑的最小驗證清單

不要只在設計文件裡假設隔離成立，上線前至少在測試環境逐項實測一次：

1. **憑證殘留驗證**：在代理執行中觸發暫停並匯出快照，檢查環境變數、磁碟與快照內容是否含任何長效金鑰。
2. **出口預設拒絕驗證**：從沙盒內嘗試連線至未列入允許清單的外部 IP 與內網中繼資料位址，確認皆在網路層被拒。
3. **記憶汙染隔離驗證**：注入一段帶指令語氣的外部文字至非受信任記憶，確認工具閘道不會因此取得更高權限。
4. **熔斷生效延遲驗證**：在代理持續呼叫工具時手動觸發 L2 熔斷，實測進行中的外部呼叫是否在預定秒數內中止。

## 九、強反方辯護：單一強模型加確定性工作流明明已經夠用，為什麼非要自找麻煩上「多代理系統」？

站在務實工程派的最強反方立場，這四道工程題本身就是「不要輕易上多代理」的最佳證據：

1. **多數被包裝成「Multi-Agent」的場景，其實只是把原本的函式呼叫套上角色扮演**：讓三個 LLM 透過自然語言傳遞訊息，既浪費 Token、拉長延遲，又把原本明確的 JSON Schema 介面退化成會產生歧義的聊天紀錄。
2. **基礎設施複雜度不成比例**：為了解決這四道題，團隊得同時自建或整合微型沙盒、短生命週期委派憑證、獨立出口代理與外部熔斷器——對 90% 的企業來說，這筆底座投資遠超過多代理帶來的邊際效果。
3. **前沿單模型的長上下文與工具呼叫能力進步極快**：昨天還需要三個 Agent 分工的任務，半年後往往一個單體模型搭配 5 個工具就能一次做完，而且少了交接損耗。

**正面回應**：這個反方幾乎應該成為每個團隊立項前的**第一道審查問題**——能用「單一模型＋確定性狀態機」解決的，**絕對不要拆成多代理**。多代理真正站得住腳的理由只有兩個：① **權限與信任邊界必須物理隔離**（例如處理不可信外部輸入的代理，絕對不能與握有寫入憑證的代理共享同一個執行環境與上下文）；② **工作負載天然是大量長尾並行、需要獨立狀態持久化的會話**。拆代理不是為了「讓模型互相討論更聰明」，而是為了**收斂單點被攻陷時的爆炸半徑**。

## 十、留給讀者的幾個問題

1. 你正在設計（或想導入）的多代理系統裡，如果把所有「角色名字」拿掉，只看資料流與權限流，它真的需要多個獨立代理，還是只是一個還沒寫清楚的狀態機？
2. 如果你系統裡某個代理此刻被外部資料裡的惡意提示詞完全接管，它能不能在 **30 秒內**用自己的憑證或網路出口碰到你不願它碰的東西？
3. 你的追蹤日誌與熔斷開關，是建在「代理自己上報」的程式碼裡，還是建在代理完全無權修改的外圍閘道上？

**延伸思考**：關於在單租戶個人代理外圍補齊確定性企業底座的具體拆解，見[基於 Hermes Agent 的企業智能體底座建設思考](https://d94807974-commits.github.io/posts/hermes-agent-enterprise-foundation/)；關於把多角色分工限制在事件表交接的實例，見[在 Doris 指標層之上組建業務監控 Agent 團隊](https://d94807974-commits.github.io/posts/doris-metric-monitoring-agent-team/)。

## 參考

1. Katelyn Lesse，The new set of problems for engineers to solve（2026-10-25；另以 X 文章發表於 2026-10-26）：https://www.katelynlesse.com/blog/new-problems-for-engineers-to-solve
2. Google Cloud，About Agent Substrate on GKE：https://docs.cloud.google.com/kubernetes-engine/ai-ml/about-agent-substrate
3. Agent Substrate，Architecture：https://ate.dev/docs/concepts/architecture/
4. Agent Substrate，Egress Credential Injection：https://ate.dev/docs/guides/egress-credential-injection/
5. Agent Substrate，v1.0.0 發行說明（2026-11-05）：https://github.com/agent-substrate/substrate/releases/tag/v1.0.0
6. Google Cloud Blog，Open infrastructure for autonomous agents comes to CNCF（2026-11-05）：https://cloud.google.com/blog/products/containers-kubernetes/open-infrastructure-for-autonomous-agents-comes-to-cncf
7. Kubernetes SIG Apps，Agent Sandbox Overview：https://agent-sandbox.sigs.k8s.io/docs/getting_started/overview/
8. Kubernetes，StatefulSets：https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/
9. IETF，RFC 8693 OAuth 2.0 Token Exchange：https://www.rfc-editor.org/rfc/rfc8693.html
10. IETF，RFC 9396 OAuth 2.0 Rich Authorization Requests：https://www.rfc-editor.org/rfc/rfc9396.html
11. IETF，RFC 7009 OAuth 2.0 Token Revocation：https://www.rfc-editor.org/rfc/rfc7009.html
12. IETF，RFC 9162 Certificate Transparency Version 2.0：https://www.rfc-editor.org/rfc/rfc9162.html
13. SPIFFE，SPIFFE Concepts：https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/
14. SPIFFE，Working with SVIDs：https://spiffe.io/docs/latest/deploying/svids/
15. OpenTelemetry，Semantic conventions for GenAI agent and framework spans：https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md
16. W3C，Trace Context（Recommendation，2021-11-23）：https://www.w3.org/TR/trace-context/
17. OWASP GenAI Security Project，Top 10 for Agentic Applications 2026（2025-12）：https://genai.owasp.org/download/52117/
18. gVisor，What is gVisor?：https://gvisor.dev/docs/
19. Firecracker，README：https://github.com/firecracker-microvm/firecracker
20. Kata Containers：https://katacontainers.io/
- [25] Flavio Copes，E2B vs Cloudflare Sandbox SDK: dedicated Firecracker vs edge containers（2026-12-30）：<https://flaviocopes.com/agent-sandboxes/e2b-vs-cloudflare-sandbox/>
- [26] StartupHub.ai，Docker picks microVMs as the agent boundary（2026）：<https://www.startuphub.ai/ai-news/artificial-intelligence/2026/docker-picks-microvms-as-the-agent-boundary>
- [27] The GitHub Blog，MCP joins the Linux Foundation（2025-12-09）：<https://blog.github.com/open-source/maintainers/mcp-joins-the-linux-foundation-what-this-means-for-developers-building-the-next-era-of-ai-tools-and-agents/>
- [28] InfoQ，Google's Agent2Agent Protocol Enters the Linux Foundation（2025-07-01）：<https://www.infoq.com/news/2025/07/agent2agent-linux-foundation/>
- [29] Forbes，Agent2Agent Joins The Agentic AI Foundation Alongside MCP（2026-08-19）：<https://www.forbes.com/sites/janakirammsv/2026/08/19/agent2agent-joins-the-agentic-ai-foundation-alongside-mcp/>
- [30] OWASP GenAI Security Project，OWASP Top 10 for Agentic Applications for 2026（2025-12-09）：<https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/>
- [31] InfoQ，OpenTelemetry Project Publishes “Demystifying OpenTelemetry” Guide（2026-02-20）：<https://www.infoq.com/news/2026/02/opentelemetry-observability/>
- [32] Apache Doris 官方文件，Release 4.2.0（2026-12-14）：<https://doris.apache.org/releases/v4.2/release-4.2.0/>

