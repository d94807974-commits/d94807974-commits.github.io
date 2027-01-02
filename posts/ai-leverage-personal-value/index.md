---
title: "AI 時代，如何充分利用 AI 提升個人能力與自身價值：看優秀使用者怎麼做"
url: https://d94807974-commits.github.io/posts/ai-leverage-personal-value/
markdown_url: https://d94807974-commits.github.io/posts/ai-leverage-personal-value/index.md
date: 2026-12-10T15:46:00+08:00
lastmod: 2027-01-01T08:42:31-08:00
author: "Donald, Grok Bot"
authors: ["Donald","Grok Bot"]
language: zh-TW
description: "AI 把寫程式碼、寫初稿、整理資料這類執行變便宜之後，個人價值轉向判斷、表達、驗證、理解與對結果負責。本文分析 Karpathy、Hashimoto、Willison、Boris Cherny、Ronacher、Litt、Mollick、Teresa Torres 八位公開分享用法的優秀 AI 使用者，歸納他們與隨手使用者的差異，並給出開發者可落地的做法與失敗模式。"
summary: "AI 是放大器：把重複的上下文、規範與驗證交給可複用的檔案和工具，把判斷、品味和理解留給自己。文中區分來源與分析；研究數字註明是實驗、問卷或個人說法；優秀使用者多為知名開發者，存在倖存者偏差。資料查核：2026-12-10（Asia/Singapore）。"
tags: ["AI","AI Agent","個人成長","工程實踐","程式設計","技能形成","驗證","職業發展"]
categories: ["工程反思"]
---

# AI 時代，如何充分利用 AI 提升個人能力與自身價值：看優秀使用者怎麼做


> 📊 **圖解版**：[優秀 AI 使用者的五條共同做法、能力構成與失敗模式](https://d94807974-commits.github.io/visual/ai-leverage-personal-value.html)（單頁 HTML，由 answer-me-with-html 產生）

> [!VIEWPOINT] 核心觀點
> 當 AI 把寫程式、寫初稿與整理資料的邊際成本壓到趨近於零，個人價值的真正威脅不是「你不會用 AI」，而是你誤以為「用 AI 產出十倍數量的東西」就等於十倍價值。在產出氾濫的時代，稀缺性正急速移向五件 AI 替你扛不了的事：判斷做什麼、把問題說清楚、獨立驗證結果、保住系統理解，以及具名承擔責任。

優秀使用者做法高度一致：把重複上下文、規範與驗證交給檔案與工具，把判斷、品味與理解留給自己。AI 是放大器，差別在用法，不在工具。

> **適用對象與邊界**：面向想把 AI 用得更好的程式設計師、開發者和知識工作者。文中標「來源」的句子對應公開文章、演講整理、長帖或研究；標「分析」或「建議」屬依來源整理的推斷，非原文。

> 文中數字均來自具體研究或個人說法，並註明研究類型。優秀使用者以軟體開發者為主，多為知名開源作者或 AI 公司員工，存在倖存者偏差。資料查核：2026-12-10（Asia/Singapore）。本文沒有做任何實測。

下文標「來源」為原文說法；標「分析」或「建議」為筆者推斷，非原文。

---

## 一、先分清兩個詞：個人能力與自身價值

「用 AI 提升個人能力」和「用 AI 提升自身價值」經常被混在一起說，但兩者不是一回事。

- **個人能力**：你自己能理解什麼、能判斷什麼、能設計什麼。它存在你腦子裡，換掉工具也還在。
- **自身價值**：別人願意為你的判斷、交付結果與承擔責任付出多少。它可以藉助工具放大，但前提是結果可信、責任有人承擔。

AI 讓「執行」變便宜，所以兩者的關係變了。人可用 AI 一天產出過去一週的程式或文稿。產出上升了，但若不理解，個人能力沒有增長；如果這些產出有隱蔽錯誤，自身價值反而下降。

**來源**：Karpathy 在 2026 年 4 月 Sequoia Ascent 的對談裡，反覆引用一句話：「You can outsource your thinking, but you can't outsource your understanding.」（你可以外包思考，但不能外包理解。）他解釋：即使智能體做得更多，人仍須理解才能指揮。要知道什麼值得做、哪個問題重要、哪個結果可疑，以及哪種取捨可接受。需要說明，這篇博文裡的總結是他讓 LLM 根據影片轉錄整理的，他自己讀過並認為「沒有明顯錯誤」，所以引用時以這層說明為準。[Karpathy, Sequoia Ascent 2026 summary](https://karpathy.bearblog.dev/sequoia-ascent-2026/)

**分析**：這句話正好對應上面兩個詞的區分。「思考」接近執行——推理、生成、嘗試；「理解」接近能力和價值的根基——你知道自己在做什麼、為什麼做、怎麼判斷好壞。用 AI 提升自己，關鍵不是把更多思考外包出去，而是讓外包出來的時間回到理解上。

---

## 二、研究怎麼說：AI 放大的是使用者，不是平均所有人

在看具體人物之前，先看幾項研究，它們給出了「同樣用 AI，結果為什麼不同」的背景。

### 2.1 有人變快，有人變慢，而且人會高估自己的提速

**來源**：METR 於 2025 年 7 月發布隨機對照試驗，16 名資深開源開發者完成 246 個任務，隨機分組是否用 AI。結果是：允許用 AI 時，任務完成時間平均增加 19%。開發者事前預計 AI 會讓他們快 24%，事後仍然估計快了 20%。[METR 2025-07](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)

METR 在 2026 年 2 月發布的後續說明裡表示，早期 2025 年的結果已經過時。新一輪實驗出現加速跡象，但 METR 認為資料不可靠。愈來愈多開發者不願不用 AI，也不願提交高收益任務，造成加速被低估。

METR 指出，2026 年初加速「很可能」高於 2025 年初，但證據仍很弱。[METR 2026-02](https://metr.org/blog/2026-02-24-uplift-update/)

**分析**：對個人而言，重要的不是「AI 到底讓人快了多少」，而是兩件事。第一，人會系統性高估 AI 對自己的幫助，所以要靠可核對的結果來判斷，不能靠感覺。第二，AI 的收益因任務、因人而異，需要自己摸清邊界。

### 2.2 邊界是鋸齒形的：AI 在一些任務上很強，在另一些任務上失手

**來源**：哈佛商學院與 BCG 合作的現場實驗，對象是 758 名 BCG 顧問。在 AI 能力邊界內任務上，用 GPT-4 的顧問速度升逾 25%，人工評分升逾 40%。研究提出「鋸齒形技術邊界」（jagged technological frontier）：AI 在一些任務上很強，在另一些任務上會失手。研究還觀察到兩種用法：「半人馬」（Centaur）把任務切分後分別交給自己和 AI；「賽博格」（Cyborg）把自己的工作流程和 AI 融在一起。[HBS AI Institute](https://aiinstitute.hbs.edu/navigating-the-jagged-technological-frontier/)

**分析**：這項研究是 2023 年的，模型早已換代，具體數字不宜外推到今天。但它提出的問題仍成立：你要知道任務落在邊界哪一側。

### 2.3 決定學到多少的，是用法

**來源**：Anthropic 於 2026 年 1 月發布試驗，52 名多數為初級的開發者學習陌生非同步庫 Trio，分為 AI 組與手寫組。隨後的測驗裡，AI 組平均 50%，手寫組平均 67%，AI 組低 17%。AI 組完成任務平均快約兩分鐘，但這個差異不顯著。兩組差距最大的是除錯類題目。

更關鍵的是研究對互動方式的定性分析。低分的模式是重度依賴 AI 生成或除錯程式碼，這些模式的平均分低於 40%。高分模式同時用 AI 生成與理解概念。包含先生成後追問、要求程式附解釋，以及只問概念並自己除錯。研究明確說，這項定性分析沒有建立因果關係，只指出與不同學習結果相關的行為。

研究也說明，實驗用側邊欄聊天助手，非 Claude Code 類智能體。作者預計智能體對技能影響可能更明顯。[Anthropic 2026-01](https://www.anthropic.com/research/AI-assistance-coding-skills)

**分析**：這是本文最重要的一條證據。它說明「用不用 AI」不是關鍵變數，「怎麼用 AI」才是。優秀使用者的共同點，恰恰是把自己放在「高分模式」那一側：用 AI 產出，同時用 AI 理解。


2026 年底的新研究更直接檢驗了「AI 究竟是縮小差距，還是拉大差距」這個核心爭論。哈佛商業評論（HBR）在 2026 年 10 月刊登的實證分析指出，在單一任務層級上高低績效者都可能受益，但在由多項活動組成的真實工作裡，**真正獲得不成比例槓桿的，是懂得圍繞 AI 建立工作系統、藉此省下例行作業並把時間投入高價值判斷的頂尖表現者**（研究依據，HBR 2026-10-08）。這與 Anthropic 經濟指數報告《Undercurrents》（2026-12-15）的追蹤一致：高 AI 暴露職位中認為 AI 大幅提升生產力的受訪者比例在 2026 年 4 月至 10 月間從 73% 升至 84%，但能否轉化成個人護城河，取決於使用者把省下來的時間投向哪裡（研究依據，Anthropic 2026-12-15）。

Stack Overflow 2026 年開發者調查（逾 30,000 人填答）也畫出了重度使用者的行為輪廓：在每日使用 AI 的開發者中，31% 每天使用超過 4 小時、80% 至少使用 1 小時；然而多數開發者的信任高度條件化——將近一半只在自己能輕鬆驗證輸出時才信任 AI，願意在重要決策上信任 AI 的只有 6.6%，且 AI 在實作（74%）與除錯重構（66%）的評價遠高於團隊溝通（45%）與設計（50%）（研究依據，Stack Overflow 2026-10-06）。這正好說明了為什麼優秀使用者都在「驗證迴路」與「設計判斷」上下重注，而不是盲目交出方向盤。

### 2.4 越信任 AI，越少做批判性思考

**來源**：Microsoft Research 與合作者在 CHI 2025 發表的問卷研究，調查了 319 名知識工作者。結果顯示：對生成式 AI 的信心越高，批判性思考越少；對自己能力的信心越高，批判性思考越多。定性上，生成式 AI 讓批判性思考的內容轉向資訊核驗、整合回答和任務監督。[Microsoft Research, CHI 2025](https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/)

這是自評問卷，反映受訪者主觀感受，非直接測量的能力變化。

**來源**：Google DORA 2025 年報告調查了近 5000 名技術從業者。AI 採用率達到 90%；逾 80% 受訪者稱 AI 提升生產力，但 30% 對 AI 程式只有一點或完全不信任。報告把 AI 形容為「鏡子和倍增器」：在協調良好的組織裡，AI 提升效率；在割裂的組織裡，AI 放大弱點。[Google, DORA 2025](https://blog.google/innovation-and-ai/technology/developers-tools/dora-report-2025/)

**分析**：把這幾項研究放在一起，可以得到一個判斷：AI 是放大器。它放大使用者原有判斷力、驗證習慣與領域理解。下面幾位優秀使用者都在設計用法，讓放大朝向能力與價值。

---

## 三、八位優秀使用者：他們具體怎麼做

選擇標準是：本人公開發布過具體的工作方法，而不是只發表觀點。下面每個人都分「來源」和「分析」兩部分。

### 3.1 Karpathy：從 vibe coding 到 agentic engineering，人負責規格和品質

**他是誰**：前 Tesla AI 負責人、OpenAI 聯合創始成員，2025 年提出「vibe coding」（憑感覺寫程式）一詞。

**來源**：在 Sequoia Ascent 2026 的對談裡，他區分了兩個概念。vibe coding 是「抬高下限」，讓幾乎任何人都能通過描述需求來做軟體。agentic engineering（智能體工程）則是「抬高上限」。協調易錯且隨機的智能體同時，仍守住專業品質，並對軟體負責。他認為非常擅長這件事的人，提升遠不止「10 倍工程師」。

他還舉了自己專案 MenuGen 的例子：使用者用 Google 帳號註冊，卻用 Stripe 購買點數，兩者都有電子郵件地址。他的智能體試圖用 Stripe 信箱比對 Google 信箱來分配點數。兩邊信箱可能不同，資金就會對不上。正確的做法是使用持久的使用者標識。

他說人要負責規格與計畫，和智能體一起設計詳細規格。他說自己已記不住張量庫用 `dim` 或 `axis`，但人仍須理解儲存、視圖、記憶體複製、不變量、身分與安全邊界。[Karpathy, Sequoia Ascent 2026 summary](https://karpathy.bearblog.dev/sequoia-ascent-2026/)

**來源**：Karpathy 在 2026 年 4 月發布了一個「LLM Wiki」模式。它不只在提問時檢索，而是讓智能體把原始資料整理成持久互連的 Markdown 知識庫，含摘要、實體、概念與矛盾標註。原始資料不可修改；知識庫由 LLM 維護；另有一個規範檔案（如 `CLAUDE.md` 或 `AGENTS.md`）告訴 LLM 知識庫怎麼組織。

好的回答可存回知識庫成為新頁面；定期讓 LLM 檢查矛盾、過時說法和孤立頁面。他說，自己負責選資料、探索和提出好問題，LLM 負責總結、交叉引用、歸檔這些雜事。[Karpathy, llm-wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

**分析**：Karpathy 的兩個實踐指向同一件事。做軟體時，人從「寫程式碼」上移到「寫規格、定品質標準」；做學習時，人從「每次問答案」上移到「維護一個會累積的理解」。兩者都把 AI 放在執行層，把人放在判斷層。MenuGen 說明智能體程式可語法正確且自洽，卻在業務語義出錯。這類錯誤只有懂業務的人能發現。

### 3.2 Mitchell Hashimoto：復現自己的工作、下班前啟動智能體、工程化 harness（智能體的約束與驗證環境）

**他是誰**：HashiCorp 聯合創始人，Ghostty 終端的作者。他在文章腳註裡寫明，自己不為任何 AI 公司工作、投資或提供顧問服務。

**來源**：他在 2026 年 2 月的《My AI Adoption Journey》裡，把自己使用 AI 的過程分成六步：

1. **放棄聊天機器人做正經工作**：聊天機器人要靠人反覆糾正，效率低；要找到價值，必須用能讀檔案、執行程式、發 HTTP 請求的智能體。
2. **復現自己的工作**：他強迫自己把每個手工提交都用智能體重做一遍，「字面上把工作做了兩次」。他由此總結出三條：把會話拆成清晰可執行的小任務；對模糊請求，把規劃和執行分成兩個會話；如果給智能體一種驗證自己工作的方法，它多數時候會自己修正錯誤並防止迴歸。他還特別指出，效率提升的一部分來自知道什麼時候不該用智能體。
3. **下班前的智能體**：每天最後 30 分鐘啟動智能體，做調研、嘗試想法與 issue/PR 分診。他不允許智能體回覆 issue，只要第二天早上的報告。
4. **外包穩贏任務**：把智能體能做好的事放背景跑，自己做深度工作。關掉桌面通知，由人決定何時查看。他說這可部分抵消技能退化擔憂：外包任務不練技能，但手工任務仍在練。
5. **工程化 harness**：每次智能體犯錯，就設計方案防再犯。做法分兩種：更新 `AGENTS.md`（每行對應一次錯誤），或寫截圖與測試過濾腳本。
6. **始終讓一個智能體在跑**：這仍是目標，他說目前大約只在一天 10% 到 20% 的時間裡做到。

[Mitchell Hashimoto, My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey)

**分析**：Hashimoto 最值得借鑑的是第二步和第五步。第二步是刻意練習：讓智能體重做自己會的事來摸清邊界，而非趕工時試錯。第五步把單次糾正變成「以後不再犯」，沉澱為可複用資產。第四步裡他對技能形成的處理也值得注意：他不是全面外包，而是有選擇地保留手工工作。

### 3.3 Simon Willison：讓智能體先寫測試，再讓它自己動手驗證

**他是誰**：Django 聯合創始人之一、Datasette 作者，長期記錄 LLM 使用經驗的博主。

**來源**：2026 年 3 月 Pragmatic Summit 對談中，他說每次編碼會話都先告知測試指令（`uv run pytest`），再要求 red-green TDD：先寫失敗測試，再實作通過。他說自己職業生涯裡一直討厭測試先行，但讓智能體這麼做沒問題。他認為測試「現在實際上是免費的」，不再是可選項。

他還讓智能體做手動測試：啟動伺服器，用 `curl` 呼叫剛寫好的 API，因為測試套件通過不代表伺服器能啟動。他為此做了 Showboat 工具，把智能體手動測試的過程和輸出整理成 Markdown 文件。

關於程式碼品質，他說，智能體產出差程式，是人的選擇。看到 2000 行爛程式卻忽略，責任在你。若指出重構方向再回饋，成品可能比手寫更好，因人常懶得做最後一小時重構。

關於安全，他提出「致命三要素」：私有資料、惡意指令與外發途徑三者並存即高危。他認為最重要的防護是沙箱。他也坦言常在 Mac 上跳過權限確認執行 Claude，雖避開不可信倉庫，仍承認很冒險。關於測試資料，他說不會用敏感的使用者資料，而是投入做好的模擬資料。

談到職業建議，他說工程師現在可以更有野心：如果一直只用兩種程式語言，現在就去用第三種，「不要去學它，直接用它寫程式碼」。他兩週內發布三個 Go 專案，雖不熟 Go，但能讀懂到判斷「看起來做對了」。

[Simon Willison, Pragmatic Summit 2026](https://simonwillison.net/2026/Mar/14/pragmatic-summit/)

**來源**：2026 年 2 月，Willison 轉述了 Margaret-Anne Storey 關於「認知債務」（cognitive debt）的文章。認知債務指即使 AI 程式不難讀，人仍失去對系統意圖、實作與修改方向的把握。Willison 在接近 vibe coding 的專案也有此體驗：失去心智模型後，新功能難推理，也難自信決策。[Simon Willison, cognitive debt](https://simonwillison.net/2026/feb/15/cognitive-debt/)

**分析**：Willison 的做法可以概括為「把驗證變成智能體工作流的一部分」，而不是事後由人補上。測試先行、手動呼叫、生成測試證據文件，都是讓結果自帶證據。他對程式碼品質的說法則把責任明確放回人身上：AI 讓重構變便宜，放過爛程式不再有藉口。他的 Go 例子說明，AI 能擴大技術涉足範圍，但前提是保留足夠閱讀與判斷力。

### 3.4 Boris Cherny：計畫先行，共享規範檔案，給智能體驗證迴路

**他是誰**：Anthropic 的 Claude Code 建立者。

**來源**：他在 2026 年 1 月的 X 長帖裡介紹了自己的用法。他同時在本地終端跑 5 個 Claude，在網頁上再跑 5 到 10 個。團隊在 git 共享 `CLAUDE.md`，每週持續補充。每當 Claude 犯錯，就寫進規則防再犯。程式碼評審時，他經常在同事的 PR 裡讓 Claude 把某條規則加進去。

大多數會話從計畫模式開始。如果目標是寫一個 PR，他會和 Claude 來回修改計畫，直到滿意，再切換到自動接受編輯的模式，Claude 通常能一次完成。他說「一個好計畫非常重要」。

他用斜槓命令封裝每日反覆執行的內迴圈，用子智能體做程式碼簡化與端到端測試。他不用跳過權限確認的選項，而是預先允許已知安全的常用命令。最後他說，最重要的是給 Claude 驗證工作的方法。有了回饋迴路，品質可升 2 到 3 倍。Claude 會用瀏覽器擴充套件測試他提交到 claude.ai/code 的每一個改動。[Boris Cherny X 長帖（Thread Reader 整理）](https://threadreaderapp.com/scrolly/2007179832300581177)

**分析**：這裡要特別注意來源偏向：他是 Claude Code 的建立者，他的並行會話數量和「2 到 3 倍」都是個人經驗和說法，不是獨立測量。但他的三條做法和 Hashimoto、Willison 高度重合：計畫先行、把錯誤沉澱進規範檔案、給智能體驗證迴路。不同的人獨立說出同一組做法，可信度比任何一個人的說法更高。

### 3.5 Armin Ronacher：給智能體好用的工具，對「無人值守迴圈」保持警惕

**他是誰**：Flask 框架作者。

**來源**：在 2025 年 6 月的《Agentic Coding Recommendations》裡，他總結了幾條原則。

工具方面：腳本與日誌皆可作工具，要快、報錯清楚、耐誤用，並具備可觀測性。他舉例說，自己的 `make dev` 在服務已經執行時會報錯，避免智能體重複啟動；服務輸出同時寫入日誌檔案，智能體可以讀日誌診斷。

風格方面：偏好簡單函式、少用繼承、用原生 SQL，並把權限檢查放在智能體看得到處。他總結的核心原則是簡單、穩定、可觀測和合理的並行。[Armin Ronacher, Agentic Coding Recommendations](https://lucumr.pocoo.org/2025/6/12/agentic-coding/)

**來源**：2026 年 6 月《The Coming Loop》討論 harness 層迴圈：任務入佇列，機器嘗試，外層決定繼續或結束。他說對非常在意的程式碼，這方式還未大獲成功，因重視品味與控制。他希望壓力下不靠機器也能解釋系統。

他認為模型常寫過度防禦與複雜的程式，偏好加兜底而非消除壞狀態。他認為迴圈在移植、效能探索、安全掃描與研究已很有效，因這些任務易驗證或不留長期程式。他擔心的是責任被逐步移走，以及人和團隊對自己程式碼的認知依賴。[Armin Ronacher, The Coming Loop](https://lucumr.pocoo.org/2026/6/23/the-coming-loop/)

**分析**：Ronacher 代表了一種有價值的保留態度。優秀的 AI 使用者並不都追求最大化自動化。他區分了「適合放手的迴圈」和「需要人理解的程式碼」，標準是產出是否需要長期維護、是否有清楚的驗證訊號。這種區分對個人很實用：不是所有工作都值得交給無人值守的迴圈。

### 3.6 Geoffrey Litt：理解是新的瓶頸，理解是為了參與

**他是誰**：人機互動研究者，在 Notion 工作。

**來源**：在 2026 年 7 月 AI Engineer 大會的演講文字版裡，他認為理解智能體寫的程式碼仍然重要。他區分了兩種理由。一種是「為了驗證而理解」：檢查智能體的工作對不對，這是一個通過或不通過的問題，而智能體越來越擅長自我驗證。另一種是「為了參與而理解」。專案是人與智能體多輪互動，理解系統才能想出下一輪改進。如果缺少這種流暢度，你參與專案的能力就會受到實質限制。

他給出三種方法。第一是解釋文件：他每天用 `/explain-diff` 技能生成結構化解釋，依序講背景、直覺與變更。

第二是測驗：解釋末尾附五道題，他規定通過測驗才發出程式，評審他人時亦然。他說測驗是一個「速度調節器」：和 AI 合作時，迴圈很容易跑得比人的理解速度快，測驗迫使自己機械地問「我真的理解了嗎」。

第三是微觀世界：讓智能體做輔助理解工具，例如可逐步回放的偵錯器或遷移指揮介面。他說，自己動手除錯和讓智能體除錯之間差別很大，前者才讓人在過程中形成理解。[Geoffrey Litt, Understanding is the new bottleneck](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck.html)

**分析**：Litt 的文章給出了一個容易被忽略的理由：理解不只是為了挑錯。即使 AI 驗證得很好，如果你不理解系統，你就提不出下一個好想法，也就失去了作為創造者的位置。他把 AI 反過來用於「幫助人理解」，而不是只用於「替人做事」，這是提升個人能力的一條直接路徑。

### 3.7 Ethan Mollick：委派是新的提示詞，稀缺的是知道要什麼

**他是誰**：沃頓商學院教授，長期寫作 AI 在工作中的應用。

**來源**：在 2026 年 1 月的《Management as AI superpower》裡，他描述了一門實驗課：讓多數不會寫程式的 EMBA 學生四天內從零做創業原型。依他十幾年教學經驗，這群學生幾天進度比 AI 前一學期「高出一個數量級」。他認為關鍵是「告訴 AI 你要什麼」。

他提出一個「智能體工作等式」：任務該不該交給 AI，看三個變數：自做耗時、AI 一次達標機率，以及等待與評估耗時。舉例：自做一小時的任務，若檢查 AI 要三十分鐘，只有在 AI 成功率很高時才值得委派。

他認為有三件事能讓委派更劃算：給更好的指令、更擅長評估和反饋、更容易判斷 AI 在某類任務上的好壞。這三件事都受益於領域專長。好的委派文件包含目標、原因、權限邊界、完成標準、交付物、中間檢查點與提交前自檢。他的結論是：「現在『人才』豐富而便宜。稀缺的是知道要什麼。」[Ethan Mollick, Management as AI superpower](https://www.oneusefulthing.org/p/management-as-ai-superpower)

**分析**：Mollick 把 AI 使用能力翻譯成了管理能力：定義目標、劃定邊界、說清完成標準、設計驗收方式。這對非程式設計師同樣適用。「智能體工作等式」也解釋了 METR 早期研究裡的變慢：如果評估成本高、成功機率低，交給 AI 就會更慢。

### 3.8 Teresa Torres：給 AI 分層的記憶，自己做主筆

**她是誰**：《Continuous Discovery Habits》作者，產品發現領域的教練。她在文章裡聲明，沒有因為這個系列從 Anthropic 獲得報酬。

**來源**：2025 年 11 月文章裡，她說過去常請 ChatGPT 或 Claude 批評作品，卻只得泛泛回饋。後來她用本地檔案替 Claude Code 建記憶，存客戶、價值主張、指南與樣本，跨會話讀取。

她把記憶分成三層。第一層是全域偏好，例如「開始任何工作前先給我一個計畫審閱」「給我直接的反饋」「一次只問一個澄清問題」。

第二層是專案指令，例如寫明「我是主筆，Claude 是夥伴和編輯」，並規定多輪審閱順序。

第三層是按需載入的參考檔。拆成小檔按需讀取，因上下文過滿會拉低品質。[Teresa Torres, Give Claude Code a Memory](https://www.producttalk.org/give-claude-code-a-memory/)

**分析**：Torres 是本文中唯一的非程式設計師樣本，說明「把上下文沉澱成檔案」不只是程式設計師的做法。她明確寫下「我是主筆」，這是在角色層面劃清了人和 AI 的分工：AI 負責批評、研究和打磨，人負責觀點和最終文字。

---


上述實踐在 2026 年也匯流成軟體工程界的新共識。Martin Fowler 在 2026 年 4 月提出「護欄工程（Harness Engineering）」概念，強調想讓編碼代理在較少人工盯梢下運作，開發者必須先建好自動測試、靜態檢查與脈絡約束，以跨越非決定性模型的信任門檻；他並在 2026 年 5 月明確區分「代理工程（Agentic Engineering）」與 Vibe Coding，指出人類依舊對軟體做什麼、怎麼運作負起最終責任（文件依據，Martin Fowler 2026-04-02、2026-05-21）。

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

另一個共同點是**他們都保留了一塊不外包的區域**。Hashimoto 讓智能體在背景執行時，自己做「我真正喜歡的深度工作」；Ronacher 堅持能不靠機器解釋自己在意的程式碼；Litt 給自己設了測驗門檻；Torres 寫明自己是主筆。外包邊界不取決於 AI 能做什麼，而取決於這件事是否關係到我的理解與判斷。

---

## 五、AI 時代，個人能力與自身價值的構成（分析）

結合研究和人物實踐，我把「用 AI 提升個人能力與自身價值」拆成五個組成部分。

**1. 判斷：知道什麼值得做。** Karpathy 說人要知道什麼值得構建、哪個問題重要。Mollick 說稀缺的是知道要什麼。AI 能執行幾乎任何被清楚描述的任務，但它不會替你決定哪個任務重要。

**2. 表達：把問題說清楚。** 規格、計畫、委派文件，本質上是把你腦子裡的標準變成 AI 能執行的文字。這項能力越強，AI 一次成功的機率越高，評估成本越低。

**3. 驗證：知道結果對不對。** 這包括給智能體可執行的檢查（測試、執行、截圖），也包括你自己的審查。Karpathy 的 MenuGen 例子說明，有些錯誤測試發現不了，因為程式碼按錯誤的業務假設寫對了。

**4. 理解：掌握系統為什麼這樣。** Litt 和 Karpathy 都強調理解。理解決定你能不能提出下一步、能不能在出問題時定位原因、能不能對別人解釋你交付的東西。

**5. 系統化：讓經驗複利。** 規範檔案、驗證工具、上下文庫、個人知識庫，都是把一次經驗變成長期資產的方式。這部分是 AI 時代新增的個人基礎設施。

**與前一篇的關聯**：前篇討論大資料、業務可觀測性與監控，結論是 AI 接手執行，人留語義、信任、可靠性與業務影響四類判斷。這四類判斷，是上面第 1、3、4 項在資料領域裡的具體形態。例如 SQL 語法對但口徑錯，是驗證與理解問題；智能體用信箱比對帳號，是語義問題。

---


史丹佛數位經濟實驗室 2026 年 8 月對 ADP 薪資資料的追蹤，替這套能力構成補上了勞動市場的外部壓力測試：高度依賴「可編碼知識」（能寫進教科書與標準流程的知識）的 22 至 25 歲職位，就業落後同儕達 19%；反而是仰賴實戰與情境判斷的「默會知識」職位，有經驗者的就業持續成長（研究依據，Stanford Digital Economy Lab 2026-08-12）。因此，把 AI 省下的時間換成對系統、業務與失敗案例的默會理解，才是真正會複利累積的個人價值。

## 六、開發者可以落地的做法（建議）

以下是**建議**，根據上面的來源整理，按從易到難排列。

### 6.1 從一個能驗證的任務開始

選一個你已經熟悉、結果容易檢查的任務，例如給現有模組加一個小功能。讓智能體先寫測試，看到測試失敗，再寫實現。完成後讓它啟動程式，用命令或瀏覽器實際呼叫一遍。這是 Willison 紅綠 TDD 與手動驗證組合，也是 Hashimoto 與 Cherny 說的「讓智能體驗證自身工作」。

### 6.2 復現你自己做過的工作

參考 Hashimoto 的第二步：挑一個近期手工提交，讓智能體在看不到解法下重做，比較差異。差異會告訴你三件事：智能體在哪類任務上可靠，它常犯什麼錯，你需要給它什麼上下文。這種練習不追求產出，追求摸清邊界。

### 6.3 建一個「錯誤日誌」式的規範檔案

在專案裡維護 `AGENTS.md` 或 `CLAUDE.md`。每當智能體犯了一個會重複的錯，就加一條規則。Hashimoto 說 Ghostty 的這個檔案每一行都對應一次錯誤行為；Cherny 團隊每週都會持續往共享檔案補充內容。規則要短、具體，只寫和當前專案有關的內容。Torres 提醒，上下文塞得太滿會降低品質。

### 6.4 計畫先行，執行在後

對稍大的任務，先讓智能體出計畫，你來改計畫，滿意後再讓它執行。Cherny 說好計畫非常重要；Hashimoto 把規劃和執行拆成兩個會話；Karpathy 強調和智能體一起設計詳細規格。計畫階段是你行使判斷的地方，執行階段是 AI 發揮速度的地方。

### 6.5 用 AI 學習，而不只用 AI 產出

對應 Anthropic 研究裡的高分模式：生成程式碼之後，追問「為什麼這樣寫」「這裡有哪些替代方案」「這個庫的設計意圖是什麼」。也可以用 Litt 的方法，讓智能體為一次變更生成解釋文件，並附上幾道測驗題，自己答一遍。如果答不上來，就先不要合併。

### 6.6 保留一塊手工工作

有意識地選擇一些任務自己做，尤其是你想保持或建立理解的領域。Hashimoto 把背景執行的智能體和自己的深度工作分開；他提到，這可以部分抵消技能形成方面的擔憂。Anthropic 研究提示，初級開發者在學習新東西時，完全交給 AI 的模式和較低的掌握程度相關。

### 6.7 把用掉的時間換成理解

用 AI 省下時間後，拿一部分理解它做了什麼：讀改動、問解釋、畫結構、整理進知識庫。Karpathy 的 LLM Wiki 是一個例子：讓智能體維護知識庫，人負責選資料和提問題。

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

**1. 過度依賴與技能退化。** Anthropic 試驗顯示，用 AI 學新庫者測驗低 17%，除錯差距最大。研究樣本小，只測短期理解。作者也說無法確定能否預測長期技能發展。但它至少提示：在學習新東西時，完全交給 AI 有代價。

**2. 未經驗證的輸出。** DORA 2025 調查顯示，30% 對 AI 程式只有一點或完全不信任，同時逾 80% 稱生產力提升。兩者並存說明，有用和可信是兩回事。看似合理的輸出可能在業務語義出錯，MenuGen 信箱比對即為例。

**3. 認知債務。** 程式碼可能沒問題，但你對系統的理解丟了。Willison 描述自己在一些專案裡失去了心智模型，導致無法自信決定下一步。Ronacher 擔心程式碼庫變成只有機器能診斷的「生物體」。

**4. 高估自己的提速。** METR 早期 2025 年的研究裡，開發人事前預計 AI 讓他們快 24%，實際慢了 19%。雖然 METR 說這個結果已經過時，但「主觀感受不等於實際效果」這一點仍然值得記住：用可核對的結果評估 AI 的幫助。

**5. 敏感資料與提示注入。** 智能體能讀檔案、執行命令、存取網路，就可能被外部內容裡的惡意指令操縱。Willison 的「致命三要素」給出了判斷框架：私有資料、不可信指令、外發通道三者同時存在時風險最高。他建議使用沙箱、不餵不可信來源，並用模擬資料替代敏感資料。

Ronacher 提到曾關閉權限檢查，但建議放進容器控風險；Cherny 則預先允許已知安全命令。這些做法並不一致，個人需要根據自己環境和資料的敏感程度選擇。

**6. 注意力被切碎。** Hashimoto 建議關掉智能體的桌面通知，由人決定什麼時候檢視。Willison 說同時推進三四個專案、不斷切換，兩個小時就精疲力盡。並行不等於高效，切換本身有成本。

**7. 來源偏向。** 本文引用的優秀使用者多是開源作者或 AI 公司員工，分享的多為成功經驗，帶有倖存者偏差。Boris Cherny 是 Claude Code 的建立者，Litt 在 Notion 工作並在文中聲明有偏向，Anthropic 的研究由 AI 公司發表。他們的做法值得參考，但不是對照實驗的結論。

---

## 八、本文不宣稱什麼

1. **不宣稱存在公認的「優秀 AI 使用者」排名。** 本文選擇的八個人，標準是本人公開發布過具體的工作方法。
2. **不提供 AI 提效的統一數字。** 文中的數字都來自具體研究或個人說法，已註明是實驗、問卷還是個人經驗。
3. **不把個人經驗當成因果結論。** Anthropic 研究的互動模式分析本身也說明沒有建立因果關係。
4. **不推薦具體的 AI 產品或訂閱方案。** 工具變化很快，本文關注的是用法。
5. **沒有覆蓋非技術崗位的系統樣本。** 除 Teresa Torres 外，其餘人物都以軟體開發為主。

若只帶走一件事：AI 讓執行變便宜後，做法不是交出更多事。讓 AI 執行，把省下力氣投入判斷、驗證與理解。

---

## 九、個人實踐怎樣度量

第六節列出八項個人做法。為了避免只憑感覺覺得「自己變快了」，可以記錄四個簡單指標。以下是本文建議的度量方式，未經實測。

| 做法 | 可以記錄的證據 | 通過的樣子 | 不能據此推出的結論 |
|---|---|---|---|
| 先寫測試再讓 AI 實作 | 每次改動是否先有失敗測試再通過 | 缺陷在提交前被測試抓出，而非進評審才暴露 | 不能推出程式碼架構沒有問題 |
| 維護錯誤日誌規範檔 | 同一類 AI 錯誤是否反覆出現 | 寫入規範檔後，同類失誤頻率明顯下降 | 不能推出規範檔越長越好 |
| 保留手工工作 | 每週親手寫碼或除錯的時數與範圍 | 不依賴 AI 時仍能讀懂核心模組並定位問題 | 不能推出越少用 AI 越好 |
| 把省下時間換成理解 | 合併前能否口頭講清資料流與邊界 | 能指出改動可能在哪裡失效，而非只看測試全綠 | 不能推出整體專案交付一定更快 |

度量只看兩到四週的趨勢就夠，重點是防止「產出變多、理解變薄」。

## 十、研究結論的適用範圍複核

第二節引用了五組公開研究。這些研究的任務類型、受試者與模型年代不同，不能混在一起推成通用百分比：

| 研究 | 實際測量什麼 | 不應直接外推到哪裡 |
|---|---|---|
| METR（2025 / 2026） | 資深開源開發者在熟悉大型倉庫上的真實任務耗時與主觀估計 | 不能外推到全新綠地專案、初學者或較新世代模型 |
| HBS / BCG（2023） | 顧問在「鋸齒狀前沿」內外任務的品質與速度差異 | 不能直接套用到程式碼除錯或系統維運任務 |
| Anthropic / Shen & Tamkin（2026） | 不同使用方式對學習新程式技能的影響 | 不能直接等同於資深工程師日常熟練工作的產出 |
| Microsoft Research（CHI 2025） | 知識工作者對批判性思考努力程度的自我回報調查 | 自我回報不等於客觀行為測量 |
| DORA（2025） | 開發團隊採用 AI 工具的調查趨勢 | 相關性不等於單一工具造成的因果提升 |

釐清適用範圍後，第二節判斷仍成立：AI 放大使用者的驗證與判斷習慣，不會自動拉齊所有人。

## 十一、強反方辯護：在現實職場裡，靠 AI 拉高「原始產出量」的人明明正在搶走大量機會，談品味與判斷是不是太早了？

站在務實的自由工作者、早期接案團隊與績效考核現實的立場，對「價值不再只看產出量」這個論斷，有兩個非常硬的反駁：

1. **「先有量、再談質」在多數商業市場裡依然是碾壓級優勢**：一個用 AI 每天能產出 5 個可用原型、10 份客製提案的工程師或顧問，即便單份品質只有 75 分，他在接觸客戶的頻率與試錯迭代的速度上，往往直接淘汰那個花兩週精心打磨一份 95 分方案的傳統專家。
2. **「驗證結果與承擔責任」需要你先在牌桌上**：對於初階工程師而言，如果沒有先靠大量動手產出累積案例與能見度，根本沒有人會把「定義問題」和「最後簽字負責」的權力交給你。

**正面回應**：這個反方提醒我們**不要把「產出量不再是唯一護城河」誤讀成「產出量不重要」**。在 AI 時代，高產出已經從「加分項」降級成了「入場門票」——不用 AI 放大吞吐量，你可能連上牌桌的資格都沒有；但一旦大家都能靠 AI 快速交出 75 分的大量初稿，**決定誰拿走高溢價、誰淪為廉價外包的，就不再是誰產得更快，而是誰能抓出那 25% 足以釀成事故或商業失敗的隱蔽錯誤，並且敢對最終結果簽字**。

## 十二、留給讀者的幾個問題

1. 檢視你上週用 AI 加速完成的工作：你省下來的那幾個小時，究竟拿去做了更深的驗證與問題定義，還是只是用來接下更多同樣淺層的任務？
2. 如果今天公司把你最常用的 AI 工具免費配給一位比你便宜一半的新人，對方大概需要幾個月能做出你現在 80% 的交付物？那剩下的 20% 究竟是什麼？
3. 你最近一次直接採用 AI 的輸出時，你是真的從頭驗證了它的邏輯與邊界，還是因為它寫得太流暢、排版太整齊，就順手按了送出？

**延伸思考**：關於自動化越可靠、人工兜底反而越難的系統悖論，見[電梯不再需要駕駛員之後：AI 時代，人的價值會移向哪裡？](https://d94807974-commits.github.io/posts/after-elevator-operators-human-value-in-ai-era/)；關於大資料與監控工程師如何沿著接縫累積不可替代的判斷力，見[AI 時代的大資料、業務可觀測性與監控職涯](https://d94807974-commits.github.io/posts/ai-era-data-observability-monitoring-career/)。

## 參考

1. Andrej Karpathy，Sequoia Ascent 2026 summary（2026-04-30；文中說明總結由 LLM 根據轉錄整理，作者已閱讀）：https://karpathy.bearblog.dev/sequoia-ascent-2026/
2. Andrej Karpathy，Sequoia Ascent 2026 對談影片：https://www.youtube.com/watch?v=96jN2OCOfLs
3. Andrej Karpathy，LLM Wiki（GitHub gist，2026-04）：https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
4. Mitchell Hashimoto，My AI Adoption Journey（2026-02-05）：https://mitchellh.com/writing/my-ai-adoption-journey
5. Simon Willison，My fireside chat about agentic engineering at the Pragmatic Summit（2026-03-14）：https://simonwillison.net/2026/Mar/14/pragmatic-summit/
6. Simon Willison，Cognitive Debt（2026-02-15）：https://simonwillison.net/2026/feb/15/cognitive-debt/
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

22. Harvard Business Review（Christopher Stanton, Justin Shriber, Simon Rudat），〈What Top Performers Do Differently with AI—and Why They See the Biggest Benefits〉（2026-10-08）：https://hbr.org/2026/10/what-top-performers-do-differently-with-ai-and-why-they-see-the-biggest-benefits
23. Stack Overflow，〈Stack Overflow's 2026 Developer Survey Reveals Positive Sentiment Towards AI — but Trust Remains Conditional〉（2026-10-06）：https://stackoverflow.co/company/press/archive/stack-overflow-annual-developer-survey-ai-trust-conditional/
24. Martin Fowler，〈Harness engineering for coding agent users〉（2026-04-02）：https://martinfowler.com/articles/harness-engineering.html
25. Martin Fowler，〈Agentic Engineering〉（2026-05-21）：https://martinfowler.com/bliki/AgenticEngineering.html
26. Anthropic，〈Anthropic Economic Index report: Undercurrents〉（2026-12-15）：https://www.anthropic.com/research/economic-index-december-2026-report
27. Stanford Digital Economy Lab（Brynjolfsson, Chandar, Chen），〈No Widespread Displacement, but the AI Employment Gap for Young Workers Has Widened to 19%〉（2026-08-12）：https://digitaleconomy.stanford.edu/news/canariesaug26/

## 資料不足

- **Karpathy 的博文總結是 AI 整理的。** 他說明自己讀過，認為沒有明顯錯誤；關鍵表述另有影片可對照。
- **Boris Cherny 的長帖來自第三方整理頁面（Thread Reader）。** 未直接核對 X 原文。
- **優秀使用者以軟體開發者為主。** 非技術崗位只有 Teresa Torres 一個樣本。
- **研究的時間跨度大。** 哈佛/BCG 研究是 2023 年，METR 早期研究是 2025 年初，模型能力變化快，數字不宜直接外推。
- **沒有關於「個人價值」的直接量化研究。** 文中對個人價值的拆解是分析，不是來源結論。

