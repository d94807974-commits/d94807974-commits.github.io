---
title: "AI 時代，如何充分利用 AI 提升個人能力與自身價值：看優秀使用者怎麼做"
url: https://d94807974-commits.github.io/posts/ai-leverage-personal-value/
markdown_url: https://d94807974-commits.github.io/posts/ai-leverage-personal-value/index.md
date: 2026-12-10T15:46:00+08:00
lastmod: 2026-12-10T15:46:00+08:00
author: "Donald"
language: zh-TW
description: "AI 把寫程式碼、寫初稿、整理資料這類執行變便宜之後，個人價值轉向判斷、表達、驗證、理解與對結果負責。本文分析 Karpathy、Hashimoto、Willison、Boris Cherny、Ronacher、Litt、Mollick、Teresa Torres 八位公開分享用法的優秀 AI 使用者，歸納他們與隨手使用者的差異，並給出開發者可落地的做法與失敗模式。"
summary: "AI 是放大器：把重複的上下文、規範與驗證交給可複用的檔案和工具，把判斷、品味和理解留給自己。文中區分來源與分析；研究數字註明是實驗、問卷或個人說法；優秀使用者多為知名開發者，存在倖存者偏差。資料查核：2026-12-10（Asia/Singapore）。"
tags: ["AI","AI 智能體","個人成長","工程實踐","程式設計","技能形成","驗證","職業發展"]
categories: ["工程反思"]
---

# AI 時代，如何充分利用 AI 提升個人能力與自身價值：看優秀使用者怎麼做


> 📊 **圖解版**：[優秀 AI 使用者的五條共同做法、能力構成與失敗模式](https://d94807974-commits.github.io/visual/ai-leverage-personal-value.html)（單頁 HTML，由 answer-me-with-html 產生）

> [!VIEWPOINT] 核心觀點
> AI 把寫程式碼、寫初稿、整理資料這類執行變便宜之後，一個人的價值不再主要來自產出多少，而來自 AI 替不了的幾件事：判斷什麼值得做、把問題說清楚、驗證結果對不對、保住自己對系統的理解，以及對結果負責。公開分享用法的優秀 AI 使用者做法高度一致：把重複的上下文、規範和驗證交給可複用的檔案和工具，把判斷、品味和對理解的掌握留給自己。AI 是放大器，差別在用法，不在工具。

> **適用對象與邊界**：面向想把 AI 用得更好的程式設計師、開發者和知識工作者。文中標「來源」的句子對應公開文章、演講整理、長帖或研究；標「分析」或「建議」的內容是依這些來源整理後的推斷，不是來源的原話。文中數字均來自具體研究或個人說法，並註明是隨機對照試驗、問卷調查或個人經驗。優秀使用者以軟體開發者為主，多為知名開源作者或 AI 公司員工，存在倖存者偏差。資料查核：2026-12-10（Asia/Singapore）。本文沒有做任何實測。

下文標「來源」的內容是公開原文的說法；標「分析」或「建議」的內容是我據此做出的推斷，不是來源的原話。

---

## 一、先分清兩個詞：個人能力與自身價值

「用 AI 提升個人能力」和「用 AI 提升自身價值」經常被混在一起說，但兩者不是一回事。

- **個人能力**：你自己能理解什麼、能判斷什麼、能設計什麼。它存在你腦子裡，換掉工具也還在。
- **自身價值**：別人願意為你的判斷、你交付的結果、你承擔的責任付出多少。它可以藉助工具放大，但前提是結果可信、責任有人承擔。

AI 讓「執行」變便宜，所以兩者的關係變了。一個人可以用 AI 在一天裡產出過去一週的程式碼或文稿，產出量上升了，但如果不理解這些產出，個人能力沒有增長；如果這些產出有隱蔽錯誤，自身價值反而下降。

**來源**：Karpathy 在 2026 年 4 月 Sequoia Ascent 的對談裡，反覆引用一句話：「You can outsource your thinking, but you can't outsource your understanding.」（你可以外包思考，但不能外包理解。）他的解釋是：即使智能體做了更多的活，人仍然需要理解，才能指揮它們——知道什麼值得做、哪個問題重要、哪個結果可疑、哪種取捨可以接受。需要說明，這篇博文裡的總結是他讓 LLM 根據影片轉錄整理的，他自己讀過並認為「沒有明顯錯誤」，所以引用時以這層說明為準。[Karpathy, Sequoia Ascent 2026 summary](https://karpathy.bearblog.dev/sequoia-ascent-2026/)

**分析**：這句話正好對應上面兩個詞的區分。「思考」接近執行——推理、生成、嘗試；「理解」接近能力和價值的根基——你知道自己在做什麼、為什麼做、怎麼判斷好壞。用 AI 提升自己，關鍵不是把更多思考外包出去，而是讓外包出來的時間回到理解上。

---

## 二、研究怎麼說：AI 放大的是使用者，不是平均所有人

在看具體人物之前，先看幾項研究，它們給出了「同樣用 AI，結果為什麼不同」的背景。

### 2.1 有人變快，有人變慢，而且人會高估自己的提速

**來源**：METR 在 2025 年 7 月發布的隨機對照試驗裡，16 名經驗豐富的開源開發者完成了 246 個真實任務，任務隨機分配為「允許用 AI」或「不允許用 AI」。結果是：允許用 AI 時，任務完成時間平均增加 19%。開發者事前預計 AI 會讓他們快 24%，事後仍然估計快了 20%。[METR 2025-07](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)

METR 在 2026 年 2 月發布的後續說明裡表示，早期 2025 年的結果已經過時。新一輪實驗的原始估計出現了加速跡象，但 METR 認為這些資料不可靠：越來越多開發者不願意在不用 AI 的條件下工作，也不願意把預期收益高的任務提交進實驗，這會把 AI 的加速效果往低估的方向偏。METR 的說法是，早期 2026 年開發者從 AI 獲得的加速「很可能」高於 2025 年初的估計，但資料對此只是很弱的證據。[METR 2026-02](https://metr.org/blog/2026-02-24-uplift-update/)

**分析**：對個人而言，重要的不是「AI 到底讓人快了多少」，而是兩件事。第一，人會系統性高估 AI 對自己的幫助，所以要靠可核對的結果來判斷，不能靠感覺。第二，AI 的收益因任務、因人而異，需要自己摸清邊界。

### 2.2 邊界是鋸齒形的：AI 在一些任務上很強，在另一些任務上失手

**來源**：哈佛商學院與 BCG 合作的現場實驗，對象是 758 名 BCG 顧問。在 AI 能力邊界之內的任務上，使用 GPT-4 的顧問速度提升超過 25%，人工評分的表現提升超過 40%。研究提出「鋸齒形技術邊界」（jagged technological frontier）：AI 在一些任務上很強，在另一些任務上會失手。研究還觀察到兩種用法：「半人馬」（Centaur）把任務切分後分別交給自己和 AI；「賽博格」（Cyborg）把自己的工作流程和 AI 融在一起。[HBS AI Institute](https://aiinstitute.hbs.edu/navigating-the-jagged-technological-frontier/)

**分析**：這項研究是 2023 年的，模型早已換代，具體數字不宜外推到今天。但它提出的問題仍然成立：你需要知道自己的任務落在邊界的哪一側。

### 2.3 決定學到多少的，是用法

**來源**：Anthropic 在 2026 年 1 月發布了一項隨機對照試驗，52 名（多數是初級）開發者學習一個陌生的 Python 非同步庫 Trio，一組可以用 AI 助手，一組手寫。隨後的測驗裡，AI 組平均 50%，手寫組平均 67%，AI 組低 17%。AI 組完成任務平均快約兩分鐘，但這個差異不顯著。兩組差距最大的是除錯類題目。

更關鍵的是研究對互動方式的定性分析。低分的模式是重度依賴 AI 生成或除錯程式碼，這些模式的平均分低於 40%。高分的模式是把 AI 同時用於生成程式碼和理解概念：生成之後追問解釋的「先生成後理解」、要求同時給出程式碼和解釋的「混合程式碼解釋」、只問概念問題並自己動手解決錯誤的「概念探究」。研究明確說，這項定性分析沒有建立因果關係，只指出與不同學習結果相關的行為。研究也說明，實驗用的是側邊欄聊天助手，不是 Claude Code 這類智能體產品，作者預計智能體對技能形成的影響可能更明顯。[Anthropic 2026-01](https://www.anthropic.com/research/AI-assistance-coding-skills)

**分析**：這是本文最重要的一條證據。它說明「用不用 AI」不是關鍵變數，「怎麼用 AI」才是。優秀使用者的共同點，恰恰是把自己放在「高分模式」那一側：用 AI 產出，同時用 AI 理解。

### 2.4 越信任 AI，越少做批判性思考

**來源**：Microsoft Research 與合作者在 CHI 2025 發表的問卷研究，調查了 319 名知識工作者。結果顯示：對生成式 AI 的信心越高，批判性思考越少；對自己能力的信心越高，批判性思考越多。定性上，生成式 AI 讓批判性思考的內容轉向資訊核驗、整合回答和任務監督。[Microsoft Research, CHI 2025](https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/)

這是自評問卷，反映的是受訪者的主觀感受，不是直接測量的能力變化。

**來源**：Google DORA 2025 年報告調查了近 5000 名技術從業者。AI 採用率達到 90%；超過 80% 的受訪者表示 AI 提升了自己的生產力；但有 30% 的受訪者對 AI 生成的程式碼只是「有一點」或「完全不」信任。報告把 AI 形容為「鏡子和倍增器」：在協調良好的組織裡，AI 提升效率；在割裂的組織裡，AI 放大弱點。[Google, DORA 2025](https://blog.google/innovation-and-ai/technology/developers-tools/dora-report-2025/)

**分析**：把這幾項研究放在一起，可以得到一個判斷：AI 是放大器。它放大使用者原有的判斷力、驗證習慣和領域理解。下面幾位優秀使用者的做法，本質上都是在設計自己的「用法」，讓放大的方向朝向能力和價值。

---

## 三、八位優秀使用者：他們具體怎麼做

選擇標準是：本人公開發布過具體的工作方法，而不是只發表觀點。下面每個人都分「來源」和「分析」兩部分。

### 3.1 Karpathy：從 vibe coding 到 agentic engineering，人負責規格和品質

**他是誰**：前 Tesla AI 負責人、OpenAI 聯合創始成員，2025 年提出「vibe coding」（憑感覺寫程式）一詞。

**來源**：在 Sequoia Ascent 2026 的對談裡，他區分了兩個概念。vibe coding 是「抬高下限」，讓幾乎任何人都能通過描述需求來做軟體。agentic engineering（智能體工程）是「抬高上限」，是在協調容易出錯、帶隨機性的智能體的同時，保持專業軟體的品質標準——不能因為 vibe coding 引入漏洞，你仍然要對自己的軟體負責。他認為，非常擅長這件事的人，獲得的提升遠不止過去說的「10 倍工程師」。

他還舉了自己專案 MenuGen 的例子：使用者用 Google 帳號註冊，卻用 Stripe 購買點數，兩者都有電子郵件地址。他的智能體試圖用 Stripe 的電子郵件去匹配 Google 的電子郵件來分配點數，但兩個電子郵件可以不同，這樣資金就對不上。正確的做法是使用持久的使用者標識。他說，人要負責規格和計畫，要和智能體一起設計一份非常詳細的規格。他還說，自己已經記不住張量庫裡用的是 `dim` 還是 `axis`，但人仍然需要理解底層概念：儲存、視圖、記憶體複製、不變量、身分、安全邊界和系統的形狀。[Karpathy, Sequoia Ascent 2026 summary](https://karpathy.bearblog.dev/sequoia-ascent-2026/)

**來源**：Karpathy 在 2026 年 4 月發布了一個「LLM Wiki」模式。它不用每次提問時從原始文件裡檢索，而是讓智能體把原始資料逐步整理成一個持久的、互相連結的 Markdown 知識庫：摘要頁、實體頁、概念頁、矛盾標註、交叉連結。原始資料不可修改；知識庫由 LLM 維護；另有一個規範檔案（如 `CLAUDE.md` 或 `AGENTS.md`）告訴 LLM 知識庫怎麼組織。好的回答可以存回知識庫成為新頁面；定期讓 LLM 檢查矛盾、過時說法和孤立頁面。他說，自己負責選資料、探索和提出好問題，LLM 負責總結、交叉引用、歸檔這些雜事。[Karpathy, llm-wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

**分析**：Karpathy 的兩個實踐指向同一件事。做軟體時，人從「寫程式碼」上移到「寫規格、定品質標準」；做學習時，人從「每次問答案」上移到「維護一個會累積的理解」。兩者都把 AI 放在執行層，把人放在判斷層。MenuGen 的例子說明，智能體寫出的程式碼可以語法正確、邏輯自洽，卻在業務語義上錯了——這類錯誤只有理解業務的人能發現。

### 3.2 Mitchell Hashimoto：復現自己的工作、下班前啟動智能體、工程化 harness（智能體的約束與驗證環境）

**他是誰**：HashiCorp 聯合創始人，Ghostty 終端的作者。他在文章腳註裡寫明，自己不為任何 AI 公司工作、投資或提供顧問服務。

**來源**：他在 2026 年 2 月的《My AI Adoption Journey》裡，把自己使用 AI 的過程分成六步：

1. **放棄聊天機器人做正經工作**：聊天機器人要靠人反覆糾正，效率低；要找到價值，必須用能讀檔案、執行程式、發 HTTP 請求的智能體。
2. **復現自己的工作**：他強迫自己把每個手工提交都用智能體重做一遍，「字面上把工作做了兩次」。他由此總結出三條：把會話拆成清晰可執行的小任務；對模糊請求，把規劃和執行分成兩個會話；如果給智能體一種驗證自己工作的方法，它多數時候會自己修正錯誤並防止迴歸。他還特別指出，效率提升的一部分來自知道什麼時候不該用智能體。
3. **下班前的智能體**：每天最後 30 分鐘啟動一個或多個智能體，做深度調研、並行嘗試模糊想法、做 issue 和 PR 的分診報告。他不允許智能體回覆 issue，只要第二天早上的報告。
4. **把「穩贏」的任務外包出去**：把智能體幾乎一定能做好的任務放在背景跑，自己去做別的深度工作。他強調要關掉智能體的桌面通知，由人決定什麼時候去看智能體，而不是反過來。他還提到，這樣做可以部分抵消 Anthropic 技能形成研究的擔憂：交給智能體的任務上不再形成技能，但自己手工做的任務上仍然在形成技能。
5. **工程化 harness（harness engineering）**：每當發現智能體犯了一個錯，就花時間設計一個方案，讓它以後不再犯。形式有兩種：一是更新 `AGENTS.md` 這類提示檔案，他說 Ghostty 的這個檔案裡每一行都對應一次智能體的錯誤行為；二是寫真正的工具，比如截圖指令碼、過濾測試的指令碼。
6. **始終讓一個智能體在跑**：這仍是目標，他說目前大約只在一天 10% 到 20% 的時間裡做到。

[Mitchell Hashimoto, My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey)

**分析**：Hashimoto 最值得借鑑的是第二步和第五步。第二步是一種刻意的學習方法：用智能體重做自己已經會做的事，藉此摸清它的邊界，而不是在趕工時被動試錯。第五步把「這次智能體犯錯了」變成「以後它不會再犯」——這是把一次性的糾正沉澱成可複用的資產。第四步裡他對技能形成的處理也值得注意：他不是全面外包，而是有選擇地保留手工工作。

### 3.3 Simon Willison：讓智能體先寫測試，再讓它自己動手驗證

**他是誰**：Django 聯合創始人之一、Datasette 作者，長期記錄 LLM 使用經驗的博主。

**來源**：在 2026 年 3 月 Pragmatic Summit 的對談裡，他說自己每次和智能體開始一個編碼會話，都會先告訴它怎麼跑測試（他用 `uv run pytest`），然後說「use red-green TDD」（紅綠測試驅動開發），也就是先寫測試、看到測試失敗、再寫實現讓測試通過。他說自己職業生涯裡一直討厭測試先行，但讓智能體這麼做沒問題。他認為測試「現在實際上是免費的」，不再是可選項。

他還讓智能體做手動測試：啟動伺服器，用 `curl` 呼叫剛寫好的 API，因為測試套件通過不代表伺服器能啟動。他為此做了 Showboat 工具，把智能體手動測試的過程和輸出整理成 Markdown 文件。

關於程式碼品質，他說，智能體產出品質差的程式碼，是你自己做的選擇：如果你看到 2000 行糟糕程式碼卻選擇忽略，那是你的責任；如果你指出該重構哪裡，再反饋給智能體，最後的程式碼可能比你手寫的更好，因為你自己往往懶得做最後那一小時的重構。

關於安全，他提出「致命三要素」（lethal trifecta）：模型能存取你的私有資料，暴露在惡意指令之下，又有把資訊發出去的途徑，三者同時具備就很危險。他認為最重要的防護是沙箱。他也坦言，自己經常在 Mac 上直接用跳過權限確認的模式執行 Claude，同時儘量不把不信任的倉庫裡的指令喂進去，並承認這仍然很冒險。關於測試資料，他說不會用敏感的使用者資料，而是投入做好的模擬資料。

談到職業建議，他說工程師現在可以更有野心：如果一直只用兩種程式語言，現在就去用第三種，「不要去學它，直接用它寫程式碼」。他說自己過去兩週發布了三個用 Go 寫的專案，而他並不是熟練的 Go 程式設計師，但能讀懂到判斷「看起來做對了」的程度。

[Simon Willison, Pragmatic Summit 2026](https://simonwillison.net/2026/Mar/14/pragmatic-summit/)

**來源**：2026 年 2 月，Willison 轉述了 Margaret-Anne Storey 關於「認知債務」（cognitive debt）的文章。認知債務指的是：即使 AI 生成的程式碼本身不難理解，參與的人也可能已經失去了對程式該做什麼、意圖如何被實現、該怎麼改的把握。Willison 說自己在一些更有野心的、接近 vibe coding 的專案裡也有這種體驗：不再有清晰的心智模型，於是每個新功能都更難推理，最後失去對下一步方向做自信決定的能力。[Simon Willison, cognitive debt](https://simonwillison.net/2026/feb/15/cognitive-debt/)

**分析**：Willison 的做法可以概括為「把驗證變成智能體工作流的一部分」，而不是事後由人補上。測試先行、手動呼叫、生成測試證據文件，都是讓結果自帶證據。他對程式碼品質的說法則把責任明確放回人身上：AI 讓重構變便宜，所以放過爛程式碼不再有藉口。他的 Go 例子說明，AI 可以擴大一個人能涉足的技術領域，但前提是保留足夠的閱讀和判斷能力。

### 3.4 Boris Cherny：計畫先行，共享規範檔案，給智能體驗證迴路

**他是誰**：Anthropic 的 Claude Code 建立者。

**來源**：他在 2026 年 1 月的 X 長帖裡介紹了自己的用法。他同時在本地終端跑 5 個 Claude，在網頁上再跑 5 到 10 個。他的團隊在 git 裡共享一份 `CLAUDE.md`，全團隊每週多次貢獻；每當看到 Claude 做錯了什麼，就把它加進這個檔案，讓它下次不再犯。程式碼評審時，他經常在同事的 PR 裡讓 Claude 把某條規則加進去。

大多數會話從計畫模式開始。如果目標是寫一個 PR，他會和 Claude 來回修改計畫，直到滿意，再切換到自動接受編輯的模式，Claude 通常能一次完成。他說「一個好計畫非常重要」。

他用斜槓命令封裝每天重複很多次的內迴圈工作流，用子智能體處理程式碼簡化和端到端測試。他不用跳過權限確認的選項，而是預先允許已知安全的常用命令。最後他說，從 Claude Code 獲得好結果最重要的一點，大概是給 Claude 一種驗證自己工作的方法；如果有這個反饋迴路，最終結果的品質會提升 2 到 3 倍。Claude 會用瀏覽器擴充套件測試他提交到 claude.ai/code 的每一個改動。[Boris Cherny X 長帖（Thread Reader 整理）](https://threadreaderapp.com/scrolly/2007179832300581177)

**分析**：這裡要特別注意來源偏向：他是 Claude Code 的建立者，他的並行會話數量和「2 到 3 倍」都是個人經驗和說法，不是獨立測量。但他的三條做法和 Hashimoto、Willison 高度重合：計畫先行、把錯誤沉澱進規範檔案、給智能體驗證迴路。不同的人獨立說出同一組做法，可信度比任何一個人的說法更高。

### 3.5 Armin Ronacher：給智能體好用的工具，對「無人值守迴圈」保持警惕

**他是誰**：Flask 框架作者。

**來源**：在 2025 年 6 月的《Agentic Coding Recommendations》裡，他總結了幾條原則。工具方面：任何東西都可以是工具，指令碼、日誌檔案都算；工具要快，要能清楚告訴智能體用錯了；工具要能抵抗「LLM 混沌猴」式的誤用；工具要提供可除錯性和可觀測性。他舉例說，自己的 `make dev` 在服務已經執行時會報錯，避免智能體重複啟動；服務輸出同時寫入日誌檔案，智能體可以讀日誌診斷。程式碼風格方面：偏好簡單程式碼，偏好函式而不是類，避免繼承和過度聰明的技巧，用原生 SQL，把重要的權限檢查放在智能體看得到的地方。他總結的核心原則是簡單、穩定、可觀測和合理的並行。[Armin Ronacher, Agentic Coding Recommendations](https://lucumr.pocoo.org/2025/6/12/agentic-coding/)

**來源**：在 2026 年 6 月的《The Coming Loop》裡，他討論了「harness 層迴圈」（harness 指包裹在智能體外面、決定任務何時繼續或結束的那一層）：任務放進佇列，機器嘗試，外層的 harness 決定是否結束，如果不結束就繼續。他說自己對非常在意的程式碼，還沒有用這種方式取得多少成功，部分原因是品味，部分原因是控制——他希望在壓力下或和別人討論時，不需要先問機器就能解釋系統做什麼。他認為現在的模型傾向於寫出過於防禦、過於複雜、區域性推理的程式碼，加兜底邏輯而不是讓壞狀態不可能出現。他認為迴圈在程式碼移植、效能探索、安全掃描和研究這類場景裡已經效果很好，這些場景要麼不產生新的長期程式碼，要麼有清楚可驗證的機械轉換。他擔心的是責任被逐步移走，以及人和團隊對自己程式碼的認知依賴。[Armin Ronacher, The Coming Loop](https://lucumr.pocoo.org/2026/6/23/the-coming-loop/)

**分析**：Ronacher 代表了一種有價值的保留態度。優秀的 AI 使用者並不都追求最大化自動化。他區分了「適合放手的迴圈」和「需要人理解的程式碼」，標準是產出是否需要長期維護、是否有清楚的驗證訊號。這種區分對個人很實用：不是所有工作都值得交給無人值守的迴圈。

### 3.6 Geoffrey Litt：理解是新的瓶頸，理解是為了參與

**他是誰**：人機互動研究者，在 Notion 工作。

**來源**：在 2026 年 7 月 AI Engineer 大會的演講文字版裡，他認為理解智能體寫的程式碼仍然重要。他區分了兩種理由。一種是「為了驗證而理解」：檢查智能體的工作對不對，這是一個通過或不通過的問題，而智能體越來越擅長自我驗證。另一種是「為了參與而理解」：一個專案是和智能體之間許多輪的迴圈，你對系統的理解，是你想出下一個改進想法的能力的一部分。如果缺少這種流暢度，你參與專案的能力就會受到實質限制。

他給出三種方法。第一是解釋文件：他做了一個每天使用的 `/explain-diff` 技能，生成結構化的程式碼解釋，先講背景，再講直覺，最後按合理順序講解程式碼變更。第二是測驗：解釋文件末尾有五道關於這次變更的問題，他的規則是「在我能通過測驗之前，不會把程式碼發給別人」，評審別人的程式碼時也一樣。他說測驗是一個「速度調節器」：和 AI 合作時，迴圈很容易跑得比人的理解速度快，測驗迫使自己機械地問「我真的理解了嗎」。第三是微觀世界：讓智能體做幫助人理解系統的工具，比如可以逐步回放執行過程的偵錯程式，或者一步步完成遷移的「指揮中心」介面。他說，自己動手除錯和讓智能體除錯之間差別很大，前者才讓人在過程中形成理解。[Geoffrey Litt, Understanding is the new bottleneck](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck.html)

**分析**：Litt 的文章給出了一個容易被忽略的理由：理解不只是為了挑錯。即使 AI 驗證得很好，如果你不理解系統，你就提不出下一個好想法，也就失去了作為創造者的位置。他把 AI 反過來用於「幫助人理解」，而不是只用於「替人做事」，這是提升個人能力的一條直接路徑。

### 3.7 Ethan Mollick：委派是新的提示詞，稀缺的是知道要什麼

**他是誰**：沃頓商學院教授，長期寫作 AI 在工作中的應用。

**來源**：在 2026 年 1 月的《Management as AI superpower》裡，他描述了一門實驗課：讓多數沒有寫過程式碼的 EMBA 學生在四天內從零建立一個創業專案，用 Claude Code 等工具做原型。他說，按他十幾年教創業的經驗估計，這些學生幾天內達到的進度，比 AI 出現前一個學期的學生「高出一個數量級」。他認為關鍵是「告訴 AI 你要什麼」。

他提出一個「智能體工作等式」：是否把任務交給 AI，取決於三個變數——人自己做要多久、AI 一次嘗試達到標準的機率、以及請求、等待和評估 AI 輸出要花的時間。他舉例說，一個你自己做一小時的任務，如果檢查 AI 的答案要三十分鐘，那只有在 AI 成功機率很高時才值得交給它。

他認為有三件事能讓委派更劃算：給更好的指令、更擅長評估和反饋、更容易判斷 AI 在某類任務上的好壞。這三件事都受益於領域專長。他列出好的委派文件通常包含的內容：要完成什麼、為什麼；委派權限的邊界在哪裡；「完成」是什麼樣；需要哪些具體產出；需要哪些中間產出來跟進進度；在告訴你完成之前應該檢查什麼。他的結論是：「現在『人才』豐富而便宜。稀缺的是知道要什麼。」[Ethan Mollick, Management as AI superpower](https://www.oneusefulthing.org/p/management-as-ai-superpower)

**分析**：Mollick 把 AI 使用能力翻譯成了管理能力：定義目標、劃定邊界、說清完成標準、設計驗收方式。這對非程式設計師同樣適用。「智能體工作等式」也解釋了 METR 早期研究裡的變慢：如果評估成本高、成功機率低，交給 AI 就會更慢。

### 3.8 Teresa Torres：給 AI 分層的記憶，自己做主筆

**她是誰**：《Continuous Discovery Habits》作者，產品發現領域的教練。她在文章裡聲明，沒有因為這個系列從 Anthropic 獲得報酬。

**來源**：在 2025 年 11 月的文章裡，她說自己以前花很多時間讓 ChatGPT 或 Claude 批評自己的作品，得到的卻是泛泛的反饋。後來她學會了「給 Claude Code 一個記憶」，用本地檔案儲存目標客戶、價值主張、產品、寫作指南和寫作樣本，讓 Claude 在不同會話之間都能讀到這些上下文。

她把記憶分成三層。第一層是全域偏好，例如「開始任何工作前先給我一個計畫審閱」「給我直接的反饋」「一次只問一個澄清問題」。第二層是專案級指令，例如在寫作工作區裡寫明「我是主筆，Claude 是我的思考夥伴和編輯」，多輪審閱按內容、結構、準確性、錯別字的順序進行。第三層是按需載入的參考上下文：不要把所有東西都塞進全域或專案檔案，而是拆成小的參考檔案，只在需要時載入，因為上下文塞得太滿會降低輸出品質。[Teresa Torres, Give Claude Code a Memory](https://www.producttalk.org/give-claude-code-a-memory/)

**分析**：Torres 是本文中唯一的非程式設計師樣本，說明「把上下文沉澱成檔案」不只是程式設計師的做法。她明確寫下「我是主筆」，這是在角色層面劃清了人和 AI 的分工：AI 負責批評、研究和打磨，人負責觀點和最終文字。

---

## 四、優秀使用者和隨手用 AI 的人，差在哪裡

把上面八個人的做法放在一起，可以看到五條反覆出現的差異。這一節是**分析**，是我對這些來源的歸納。

| 維度 | 隨手使用 | 優秀使用者 | 對應來源 |
|---|---|---|---|
| 問題定義 | 一句話丟給 AI，看它給什麼 | 先寫規格或計畫，說清目標和完成標準 | Karpathy、Cherny、Mollick、Torres |
| 上下文 | 每次對話重新解釋 | 把偏好、規範、領域知識沉澱成檔案 | Hashimoto、Cherny、Torres、Karpathy（LLM Wiki） |
| 驗證 | 看一眼覺得對就接受 | 讓智能體先寫測試、自己跑起來驗證、留下證據 | Willison、Hashimoto、Cherny |
| 錯誤處理 | 糾正這一次 | 把錯誤寫進規範檔案或工具，讓它不再發生 | Hashimoto、Cherny |
| 理解 | 產出就結束 | 追問解釋、做測驗、保留手工工作 | Litt、Hashimoto、Anthropic 研究 |

這五條背後有一個共同結構：**優秀使用者把「和 AI 協作」本身當成一個需要設計的系統。** 他們投入時間建設的不是某一次提示詞，而是一套會複利的東西：規範檔案、驗證工具、上下文庫、知識庫。每一次錯誤都讓這套系統更好一點。

另一個共同點是**他們都保留了一塊不外包的區域**。Hashimoto 讓智能體在背景執行時，自己做「我真正喜歡的深度工作」；Ronacher 堅持能不靠機器解釋自己在意的程式碼；Litt 給自己設了測驗門檻；Torres 寫明自己是主筆。外包的邊界不是由 AI 能做什麼決定的，而是由「這件事是否關係到我的理解和判斷」決定的。

---

## 五、AI 時代，個人能力與自身價值的構成（分析）

結合研究和人物實踐，我把「用 AI 提升個人能力與自身價值」拆成五個組成部分。

**1. 判斷：知道什麼值得做。** Karpathy 說人要知道什麼值得構建、哪個問題重要。Mollick 說稀缺的是知道要什麼。AI 能執行幾乎任何被清楚描述的任務，但它不會替你決定哪個任務重要。

**2. 表達：把問題說清楚。** 規格、計畫、委派文件，本質上是把你腦子裡的標準變成 AI 能執行的文字。這項能力越強，AI 一次成功的機率越高，評估成本越低。

**3. 驗證：知道結果對不對。** 這包括給智能體可執行的檢查（測試、執行、截圖），也包括你自己的審查。Karpathy 的 MenuGen 例子說明，有些錯誤測試發現不了，因為程式碼按錯誤的業務假設寫對了。

**4. 理解：掌握系統為什麼這樣。** Litt 和 Karpathy 都強調理解。理解決定你能不能提出下一步、能不能在出問題時定位原因、能不能對別人解釋你交付的東西。

**5. 系統化：讓經驗複利。** 規範檔案、驗證工具、上下文庫、個人知識庫，都是把一次經驗變成長期資產的方式。這部分是 AI 時代新增的個人基礎設施。

**與上一篇職業路徑文章的關聯**：上一篇討論大資料、業務可觀測性和監控時，結論是 AI 最先接手重複執行，人留下四類判斷：語義與建模、信任與契約、可靠性與錯誤預算、業務影響。這四類判斷，是上面第 1、3、4 項在資料領域裡的具體形態。例如，一條 SQL 語法正確但口徑錯誤，就是「驗證」和「理解」的問題；一個智能體用電子郵件去匹配兩個帳號，就是「語義」的問題。

---

## 六、開發者可以落地的做法（建議）

以下是**建議**，根據上面的來源整理，按從易到難排列。

### 6.1 從一個能驗證的任務開始

選一個你已經熟悉、結果容易檢查的任務，例如給現有模組加一個小功能。讓智能體先寫測試，看到測試失敗，再寫實現。完成後讓它啟動程式，用命令或瀏覽器實際呼叫一遍。這是 Willison 的紅綠測試驅動開發和手動驗證的組合，也是 Hashimoto 和 Cherny 說的「給智能體驗證自己工作的方法」。

### 6.2 復現你自己做過的工作

參考 Hashimoto 的第二步：挑一個你最近手工完成的提交，讓智能體在看不到你的解法的情況下重做一遍，比較兩者的差異。差異會告訴你三件事：智能體在哪類任務上可靠，它常犯什麼錯，你需要給它什麼上下文。這種練習不追求產出，追求摸清邊界。

### 6.3 建一個「錯誤日誌」式的規範檔案

在專案裡維護 `AGENTS.md` 或 `CLAUDE.md`。每當智能體犯了一個會重複的錯，就加一條規則。Hashimoto 說 Ghostty 的這個檔案每一行都對應一次錯誤行為；Cherny 的團隊每週多次往共享檔案裡加內容。規則要短、具體，只寫和當前專案有關的內容。Torres 提醒，上下文塞得太滿會降低品質。

### 6.4 計畫先行，執行在後

對稍大的任務，先讓智能體出計畫，你來改計畫，滿意後再讓它執行。Cherny 說好計畫非常重要；Hashimoto 把規劃和執行拆成兩個會話；Karpathy 強調和智能體一起設計詳細規格。計畫階段是你行使判斷的地方，執行階段是 AI 發揮速度的地方。

### 6.5 用 AI 學習，而不只用 AI 產出

對應 Anthropic 研究裡的高分模式：生成程式碼之後，追問「為什麼這樣寫」「這裡有哪些替代方案」「這個庫的設計意圖是什麼」。也可以用 Litt 的方法，讓智能體為一次變更生成解釋文件，並附上幾道測驗題，自己答一遍。如果答不上來，就先不要合併。

### 6.6 保留一塊手工工作

有意識地選擇一些任務自己做，尤其是你想保持或建立理解的領域。Hashimoto 把背景執行的智能體和自己的深度工作分開；他提到，這可以部分抵消技能形成方面的擔憂。Anthropic 研究提示，初級開發者在學習新東西時，完全交給 AI 的模式和較低的掌握程度相關。

### 6.7 把用掉的時間換成理解

如果你用 AI 節省了時間，至少拿出一部分去理解 AI 做了什麼：讀關鍵改動、問解釋、畫系統結構、整理進個人知識庫。Karpathy 的 LLM Wiki 是一個例子：讓智能體維護知識庫，人負責選資料和提問題。

### 6.8 用下班前的時間做調研和分診

參考 Hashimoto 的第三步：在一天結束前啟動智能體做調研、整理 issue、嘗試模糊想法，第二天早上從它的報告開始。他把智能體定位為「熱啟動」，而不是替代自己的判斷。

### 一個可以參考的日常迴圈（建議）

```text
1. Plan:   write a short spec (goal, constraints, done criteria, checks)
2. Run:    let the agent implement with test-first development
3. Verify: run tests, start the service, exercise it manually, keep evidence
4. Learn:  ask the agent to explain the change; answer your own quiz
5. Record: add recurring mistakes to AGENTS.md / CLAUDE.md
```

---

## 七、邊界與失敗模式

**1. 過度依賴與技能退化。** Anthropic 的隨機對照試驗顯示，用 AI 學習新庫的一組測驗分數低 17%，差距最大的是除錯。研究樣本小，而且只測了任務後不久的理解，作者也說不能確定短期測驗表現能否預測長期技能發展。但它至少提示：在學習新東西時，完全交給 AI 有代價。

**2. 未經驗證的輸出。** DORA 2025 調查中，30% 的受訪者對 AI 程式碼只是「有一點」或「完全不」信任，同時超過 80% 表示 AI 提升了生產力。兩者並存說明，有用和可信是兩回事。看起來合理的輸出可能在業務語義上是錯的，MenuGen 的電子郵件匹配就是例子。

**3. 認知債務。** 程式碼可能沒問題，但你對系統的理解丟了。Willison 描述自己在一些專案裡失去了心智模型，導致無法自信決定下一步。Ronacher 擔心程式碼庫變成只有機器能診斷的「生物體」。

**4. 高估自己的提速。** METR 早期 2025 年的研究裡，開發人事前預計 AI 讓他們快 24%，實際慢了 19%。雖然 METR 說這個結果已經過時，但「主觀感受不等於實際效果」這一點仍然值得記住：用可核對的結果評估 AI 的幫助。

**5. 敏感資料與提示注入。** 智能體能讀檔案、執行命令、存取網路，就可能被外部內容裡的惡意指令操縱。Willison 的「致命三要素」給出了判斷框架：私有資料、不可信指令、外發通道三者同時存在時風險最高。他的建議包括沙箱、不把不信任的來源餵給智能體、用模擬資料代替敏感使用者資料。Ronacher 在 2025 年提到自己關閉權限檢查，但建議把開發環境放進容器來管理風險；Cherny 則不用跳過權限的選項，而是預先允許已知安全的命令。這些做法並不一致，個人需要根據自己環境和資料的敏感程度選擇。

**6. 注意力被切碎。** Hashimoto 建議關掉智能體的桌面通知，由人決定什麼時候檢視。Willison 說同時推進三四個專案、不斷切換，兩個小時就精疲力盡。並行不等於高效，切換本身有成本。

**7. 來源偏向。** 本文引用的優秀使用者多數是知名開源作者或 AI 公司員工，他們公開分享的是自己的成功經驗，帶有倖存者偏差。Boris Cherny 是 Claude Code 的建立者，Litt 在 Notion 工作並在文中聲明有偏向，Anthropic 的研究由 AI 公司發表。他們的做法值得參考，但不是對照實驗的結論。

---

## 八、本文不宣稱什麼

1. **不宣稱存在公認的「優秀 AI 使用者」排名。** 本文選擇的八個人，標準是本人公開發布過具體的工作方法。
2. **不提供 AI 提效的統一數字。** 文中的數字都來自具體研究或個人說法，已註明是實驗、問卷還是個人經驗。
3. **不把個人經驗當成因果結論。** Anthropic 研究的互動模式分析本身也說明沒有建立因果關係。
4. **不推薦具體的 AI 產品或訂閱方案。** 工具變化很快，本文關注的是用法。
5. **沒有覆蓋非技術崗位的系統樣本。** 除 Teresa Torres 外，其餘人物都以軟體開發為主。

如果只帶走一件事：AI 讓執行變便宜之後，提升個人能力和自身價值的辦法，不是把更多事情交給 AI，而是把 AI 用在執行上，把省下的力氣用在判斷、驗證、理解和把經驗沉澱成系統上。

---

## 參考

1. Andrej Karpathy，Sequoia Ascent 2026 summary（2026-04-30；文中說明總結由 LLM 根據轉錄整理，作者已閱讀）：https://karpathy.bearblog.dev/sequoia-ascent-2026/
2. Andrej Karpathy，Sequoia Ascent 2026 對談影片：https://www.youtube.com/watch?v=96jN2OCOfLs
3. Andrej Karpathy，LLM Wiki（GitHub gist，2026-04）：https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
4. Mitchell Hashimoto，My AI Adoption Journey（2026-02-05）：https://mitchellh.com/writing/my-ai-adoption-journey
5. Simon Willison，My fireside chat about agentic engineering at the Pragmatic Summit（2026-03-14）：https://simonwillison.net/2026/Mar/14/pragmatic-summit/
6. Simon Willison，How Generative and Agentic AI Shift Concern from Technical Debt to Cognitive Debt（2026-02-15）：https://simonwillison.net/2026/feb/15/cognitive-debt/
7. Simon Willison，Red/green TDD - Agentic Engineering Patterns：https://simonwillison.net/guides/agentic-engineering-patterns/red-green-tdd/
8. Simon Willison，AI should help us produce better code - Agentic Engineering Patterns：https://simonwillison.net/guides/agentic-engineering-patterns/better-code/
9. Boris Cherny，How I use Claude Code（X 長帖，2026-01-02，Thread Reader 整理）：https://threadreaderapp.com/scrolly/2007179832300581177
10. Armin Ronacher，Agentic Coding Recommendations（2025-06-12）：https://lucumr.pocoo.org/2025/6/12/agentic-coding/
11. Armin Ronacher，The Coming Loop（2026-06-23）：https://lucumr.pocoo.org/2026/6/23/the-coming-loop/
12. Geoffrey Litt，Understanding is the new bottleneck（2026-07）：https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck.html
13. Ethan Mollick，Management as AI superpower（2026-01-27）：https://www.oneusefulthing.org/p/management-as-ai-superpower
14. Teresa Torres，Stop Repeating Yourself: Give Claude Code a Memory（2025-11-05）：https://www.producttalk.org/give-claude-code-a-memory/
15. Anthropic，How AI assistance impacts the formation of coding skills（2026-01-29）：https://www.anthropic.com/research/AI-assistance-coding-skills
16. Shen & Tamkin，How AI Impacts Skill Formation（arXiv 2601.20245）：https://arxiv.org/abs/2601.20245
17. METR，Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity（2025-07-10）：https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/
18. METR，We are Changing our Developer Productivity Experiment Design（2026-02-24）：https://metr.org/blog/2026-02-24-uplift-update/
19. Harvard Business School AI Institute，Navigating the Jagged Technological Frontier（2023-09-21）：https://aiinstitute.hbs.edu/navigating-the-jagged-technological-frontier/
20. Microsoft Research，The Impact of Generative AI on Critical Thinking（CHI 2025）：https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/
21. Google，How are developers using AI? Inside our 2025 DORA report（2025-09-23）：https://blog.google/innovation-and-ai/technology/developers-tools/dora-report-2025/

## 資料不足

- **Karpathy 的博文總結是 AI 整理的。** 他說明自己讀過，認為沒有明顯錯誤；關鍵表述另有影片可對照。
- **Boris Cherny 的長帖來自第三方整理頁面（Thread Reader）。** 未直接核對 X 原文。
- **優秀使用者以軟體開發者為主。** 非技術崗位只有 Teresa Torres 一個樣本。
- **研究的時間跨度大。** 哈佛/BCG 研究是 2023 年，METR 早期研究是 2025 年初，模型能力變化快，數字不宜直接外推。
- **沒有關於「個人價值」的直接量化研究。** 文中對個人價值的拆解是分析，不是來源結論。

