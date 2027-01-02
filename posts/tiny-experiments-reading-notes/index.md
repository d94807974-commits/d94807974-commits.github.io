---
title: "《微小實驗》讀書筆記：當目標從「一定要達成的終點」變成「10 天可驗證的假設」"
url: https://d94807974-commits.github.io/posts/tiny-experiments-reading-notes/
markdown_url: https://d94807974-commits.github.io/posts/tiny-experiments-reading-notes/index.md
date: 2027-01-01T02:24:00+08:00
lastmod: 2027-01-01T08:50:11-08:00
author: "Donald, Grok Bot"
authors: ["Donald","Grok Bot"]
language: zh-TW
description: "安-勞拉・勒孔夫（Anne-Laure Le Cunff）《微小實驗》（Tiny Experiments, 2025）讀書筆記：依據 Penguin Random House 官方介紹與作者 Ness Labs 公開框架（PACT、認知腳本、Plus Minus Next），將書中的非線性實驗思維對照軟體工程的假設驅動開發與探索—利用權衡，並釐清它何時失效。"
summary: "《微小實驗》（2025）讀書筆記：用 PACT 取代僵化的 SMART 目標，看實驗思維如何對應工程裡的假設驗證與探索—利用權衡，以及哪些人生決定不適合只做小實驗。"
tags: ["讀書筆記","微小實驗","Anne-Laure Le Cunff","實驗思維","個人成長","決策"]
categories: ["閱讀筆記"]
---

# 《微小實驗》讀書筆記：當目標從「一定要達成的終點」變成「10 天可驗證的假設」


> 📊 **圖解版**：[PACT 實驗契約、三大認知腳本與探索—利用權衡](https://d94807974-commits.github.io/visual/tiny-experiments-reading-notes.html)（單頁 HTML，由 answer-me-with-html 產生）

> [!VIEWPOINT] 核心觀點
> 《微小實驗》的核心貢獻不是「把大目標拆小」，而是**把目標的性質從「成王敗寇的承諾」改寫成「收集證據的假設」**：透過有時間邊界的 PACT（承諾行動而非綁死結果），在不確定環境中大幅降低試錯與認知防衛的心理成本；但這套方法只解決「方向不清時的探索（Exploration）」，一旦遇到需要長期複利累積或高不可逆成本的承諾（Exploitation），過度迷戀小實驗反而會讓你永遠停在淺嘗輒止。

> 素材說明：我沒有讀過《微小實驗》全書正文。本文對書中主張與工具的整理，依據出版社 Penguin Random House 的官方書籍介紹（2025 年 3 月出版），以及作者 Anne-Laure Le Cunff 在其個人平台 Ness Labs 公開發表的《Tiny Experiments》官方工具包（Experimentalist Toolkit）、讀書會指南與相關原文（〈SMART goals are not so smart: make a PACT instead〉、〈How to overwrite your cognitive scripts〉、〈Plus Minus Next journaling〉）。文中明確區分「作者公開資料所述主張」與「本文的跨領域與工程分析」。

## 一、書籍資訊與作者背景

《微小實驗：如何在目標驅動的世界中自由生活》（原書名 *Tiny Experiments: How to Live Freely in a Goal-Obsessed World*）由神經科學研究者、創業者暨知名電子報 Ness Labs 創辦人安-勞拉・勒孔夫（Anne-Laure Le Cunff）撰寫，英文精裝原版由 Penguin Random House（Crown）於 2025 年 3 月 4 日出版（304 頁，ISBN 9780593715130）。中文引進版以《微小實驗》／《小實驗》等譯名推廣。

Penguin Random House 的官方簡介點出全書的出發點：

> 人生不是線性的，但我們總是不斷試圖把人生塞進線性目標裡：四年大學學位、十年職涯規劃、三十年房貸。如果我們不把不確定性當成威脅，而是當成擴展可能性的實驗空間呢？

這本書之所以在 2025 年引起許多知識工作者與工程師共鳴，是因為在技術典範與職涯路徑高度動盪的時代，傳統的「五年職涯規劃」往往在第二年就過期了；而當人把自我價值綁定在一個已經過期的線性目標上，放棄就會被體驗成「失敗」，硬撐又會陷入內耗。

## 二、書中核心框架（依出版社與 Ness Labs 官方公開資料）

從 Ness Labs 的官方 *Experimentalist Toolkit* 與相關文章，可以看到全書圍繞四個階段展開：**Pact（立約）→ Act（行動）→ React（反思調整）→ Impact（擴大影響）**。其中最具操作性的三個工具是：

### 1. 用 PACT 取代 SMART 目標
作者在 Ness Labs 文章〈SMART goals are not so smart: make a PACT instead〉中指出，傳統 SMART 目標（Specific, Measurable, Achievable, Relevant, Time-bound）適合「路徑已明確、只差執行」的任務，但在探索未知方向時，提前逼自己定下「六個月內拿到某個量化結果」，反而容易因為無法預測而引發拖延或挫敗。

因此她提出 **PACT**（小實驗契約）：
- **Purposeful（有意義）**：與你當下真正在意的好奇心或價值對齊，而不是照抄別人的成功範本。
- **Actionable（可執行）**：聚焦在**你可以 100% 控制的行動輸出**，而不是你控制不了的外部結果（例如「每天寫 30 分鐘技術筆記，持續 10 天」，而不是「這個月文章破萬閱讀」）。
- **Continuous（持續重複）**：透過重複動作收集真實回饋，而不是一次性賭博。
- **Trackable（可追蹤）**：記錄有沒有做（Yes/No）與過程觀察，不靠模糊的感覺回顧。

寫成一句標準的 PACT 句型就是：**「我將在接下來 [時間或次數] 內，執行 [具體行動]。」** 實驗期滿後，沒有「成功或失敗」，只有三個中性選項：**繼續（persist）、暫停（pause）、或轉向（pivot）**。

### 2. 辨識並改寫隱形的「認知腳本」（Cognitive Scripts）
在出版社簡介與 Ness Labs〈How to overwrite your cognitive scripts〉中，作者指出我們之所以不敢做實驗，常常是被三個無意識的社會腳本綁住（依 Ness Labs 公開框架整理）：
- **續集腳本（The Sequel Script）**：因為過去已經投入了幾年（沉沒成本），所以下一步必須延續過去的軌道。
- **討好腳本（The Crowdpleaser Script）**：用外界的掌聲、頭銜與同儕比較來定義目標，而非自己的好奇心。
- **史詩腳本（The Epic Script）**：覺得要做就必須幹一番驚天動地的大事、找到唯一的「人生天命」，結果在等待完美靈感時動彈不得。

### 3. Plus Minus Next（＋／－／→）輕量復盤法
在〈Plus Minus Next journaling〉中，作者提供了一個極低門檻的實驗紀錄格式——在筆記本上畫三欄：
- **Plus（＋）**：這段期間什麼有效、帶來能量？
- **Minus（－）**：什麼卡住了、消耗能量？
- **Next（→）**：下一個週期我打算調整哪一個變數繼續測？

這套格式刻意避開「我是不是不夠自律」的人格審判，把注意力拉回「哪個實驗條件需要微調」。

## 三、跨領域對照：把人生當 A/B 測試與「多臂老虎機」，類比何時成立、何時斷裂？

工程師看到「假設 → 行動 → 觀測 → 繼續／轉向」，立刻會聯想到軟體工程的**假設驅動開發（Hypothesis-Driven Development）**與統計／強化學習裡的**探索—利用權衡（Exploration–Exploitation Trade-off，經典模型如多臂老虎機 Multi-Armed Bandit）**。

我們必須嚴格檢驗這個類比的第一性原理：

**類比成立的地方：**
- **資訊價值（Value of Information）真實存在**：當你對某個新方向（例如轉型做 AI 應用工程師、寫公開技術部落格、嘗試獨立開發）的真實回報分布一無所知時，花 10 天低成本做一次真實輸出所換來的「一手資料」，資訊密度遠高於在腦中空想半年。這在決策理論上就是透過低成本探索降低不確定性。
- **可控變數與結果變數的分離**：如同線上實驗裡我們控制的是功能開關（treatment）而非直接命令轉化率上升，PACT 把承諾綁在可控行動上，大幅降低了因為外部雜訊（演算法波動、市場景氣）導致的情緒崩潰。

**類比斷裂的地方（不能把人生硬套成軟體 A/B 測試）：**
- **軟體實驗有大樣本與獨立同分布，人生實驗樣本數只有 1 且有路徑依賴**：網站可以同時把 10 萬名使用者隨機分到 A/B 兩組跑出統計顯著性；但你不能同時活出兩條人生時間線。你花 30 天做的個人實驗，受當時體力、情緒、運氣的雜訊干擾極大，**不能把短期沒有正向回饋直接誤判成「這條路不行」**。
- **許多高價值回報具有極長的延遲（Long-Horizon Compounding）**：寫作、深度技術積累、建立長期信任關係、健身增肌，在頭 10 天甚至頭 3 個月幾乎看不到顯著外部成果。如果每個實驗都只跑 14 天就急著用「Plus/Minus」決定轉向，你會系統性地淘汰所有「前期回報為負、後期指數爆發」的高價值領域，最後只留下短平快的廉價回饋。

## 四、工程師的實作方式：把「微小實驗」放進技術學習與職涯探索

如果你正面臨技術方向焦慮（例如不知道該深入底層資料庫、轉向 AI Agent 工程，還是做技術管理），可以用以下方式設計一個不內耗的實驗週期（以下為方法示範）：

| 傳統線性目標（容易內耗） | 微小實驗 PACT 改寫（可驗證） | 期滿檢核指標（不問成敗，只問證據） |
| :--- | :--- | :--- |
| 「今年我要成為 AI Agent 架構師」 | 「接下來 14 天，每天下班花 45 分鐘，用公開框架實作一個能查文件並寫測試的最小原型」 | 14 天後：動手時我是越做越興奮，還是每晚都在拖延？產出的原型讓我發現了哪 3 個真實工程難點？ |
| 「我要開始寫深度技術部落格並建立影響力」 | 「接下來 4 週，每週日發布 1 篇 2,000 字以上的系統設計復盤筆記，不看點閱數」 | 4 週後：寫作是否真的倒逼我釐清了技術盲點？維持這個節奏是否擠壓了睡眠與主業？ |
| 「我要改善團隊 Code Review 文化」 | 「接下來 2 個 Sprint，我自己在每次 PR 描述裡先附上『最需要別人幫我挑刺的 2 個風險點』」 | 2 個 Sprint 後：審查意見是否從抓排版變成討論設計風險？有沒有同事開始模仿這個格式？ |

## 五、失效邊界：四種「不該只靠微小實驗」的情境

1. **不可逆的高風險決策（One-Way Doors）**：簽署競業條款、背負大額負債、承擔核心生產資料庫的架構遷移，這些決定沒有「試跑 10 天不喜歡就回滾」的空間，需要的是前期嚴謹的風險評估與[預先承諾](https://d94807974-commits.github.io/posts/precommitment-under-uncertainty-engineer-view/)，而不是輕鬆試試看；當探索結束進入聚焦執行階段時，則更適合切換到[《精要主義》×《輕鬆主義》](https://d94807974-commits.github.io/posts/essentialism-effortless-integrated-notes/)的減法思維。
2. **需要長期單調累積的護城河**：語言、演算法功底、大型系統的長期維運經驗、親密關係的維繫，本質上都靠「明知短期平淡仍選擇留下來」的承諾。把「實驗心態」濫用到人際關係或深水區專業，會變成逃避深耕的藉口。
3. **生存與合規底線**：有些事不是用來探索喜不喜歡的（例如資安合規、醫療遵囑、財務安全墊），必須用硬性規範與清單守住，而不是用好奇心去測邊界。
4. **過度紀錄本身成為新形式拖延**：如果花兩小時整理精美的 Notion 實驗看板與 Plus-Minus-Next 模板，卻只花十分鐘做真正的行動，那就只是把「目標焦慮」換成了「實驗方法論焦慮」。

## 六、習慣形成實證反證與三週 PACT 驗證實驗

### 6.1 時間窗口的實證修正：10 天夠不夠「養成習慣」？
許多讀者看到《微小實驗》裡的短期 PACT（例如 10 天或 14 天），容易誤以為「做完 10 天就能養成新習慣」。這裡必須核對行為科學的實證基準：Lally et al. (2010) 在 *European Journal of Social Psychology* 追蹤 96 名受試者在真實生活中的習慣養成曲線，發現一個新行為達到自動化高原（asymptote of automaticity）所需時間的**中位數是 66 天**，且個體與行為複雜度差異極大（範圍從 **18 天到 254 天**）。換句話說，**10–14 天的微小實驗，科學上能驗證的是「這個方向值不值得繼續投入（探索資訊）」與「執行阻力在哪裡」，遠不足以完成自動化習慣的固化**——驗證通過後，仍須切換為至少 2–3 個月的持續累積（利用階段）。

2024 至 2026 年的新一代習慣形成系統性回顧，更精確地更新了 Lally (2010) 之後的實證全貌：

- **2024 年習慣形成時間系統性回顧與統合分析（Singh et al., *Healthcare*, 2024, PubMed 39685110）**：這項納入 **20 項實驗研究、2,601 名參與者**的統合分析指出，健康相關行為達到習慣自動化的**中位數時間約為 59 至 66 天，平均值則高達 106 至 154 天，個體差異極大（4 至 335 天）**；介入前後習慣分數的標準化均差達 0.69（95% CI: 0.49–0.88），且「晨間練習」與「由當事人自主選擇的習慣」顯著較容易穩固（研究依據）。但作者也誠實指出，納入研究中多數（11/20）存在較高偏誤風險。
- **習慣的形成與退化雙軌跡（2026 年預註冊再分析, PubMed 42053513；數位行為改變系統綜述, 2024, PubMed 38787601）**：2026 年針對 6 個月縱貫追蹤（N = 254）的預註冊再分析發現，習慣並非單向線性累積，而是分成「形成」與「退化」兩條軌跡；真正顯著預測習慣強度的六個決定因子是：**自主動機、行為頻率、情境穩定性、感到有精力、感到愉悅（正向）與主觀困難度（負向）**（研究依據）。
- **回頭看 *Tiny Experiments* 的真實定位（2025 書評與作者訪談, Writer's Fun Zone 2025-06；HyperWeb 2025 書評）**：把這些新證據對照勒孔夫在 2025 年新書訪談裡的表述，就更清楚 PACT 的正確定位：**10 天的微小實驗並不是用來在 10 天內把習慣鎖死，而是用來低成本測試「這個行為我有沒有自主動機、難度會不會過高、情境能不能穩定觸發」——通過篩選的實驗，才值得投入接下來的 60 至 100 天去真正固化。**

### 6.2 給讀者的 2–3 週自我驗證實驗（含通過／失敗判據）
挑一個你已經拖延超過兩個月、卻一直覺得「應該做」的個人或技術方向：
- **動作**：寫下一句標準 PACT（「接下來 14 天，我每天固定在 [時段] 執行 [100% 可控的最小動作 30 分鐘]」），每晚只記錄 Yes/No 與 3 行 Plus / Minus / Next，不看外部點閱、不問最終成敗。
- **通過判據**：14 天內完成率 ≥ **70%（至少 10 天）**，且在第 14 天能寫出至少 3 條「只有親手做過才知道的一手觀察」，據此理性決定繼續（升級為 60 天深耕）、轉向或果斷放棄。
- **失敗判據**：14 天完成率低於 40%，或你花在設計紀錄工具的時間超過實際執行時間——這通常代表你的 PACT 切得太大、觸發時段沒固定，或是你其實並不在意這件事（只是受「討好／史詩腳本」驅動）。

## 七、強反方辯護：凡事都做成「10 天低風險小實驗」，會不會讓你永遠只敢在淺水區打轉？

站在推崇深度專注與破釜沉舟式大承諾的反方立場，把人生與職涯目標改寫成一個個 PACT 微小實驗，有一個非常尖銳的漏洞：

1. **許多真正有複利回報的突破，天生存在「非線性門檻」——淺嘗 10 天根本測不出真實訊號**：學一門底層系統語言、建立高信任的長期關係、或做出一款硬核技術產品，前 30 天往往只有挫敗感與零回饋；如果 14 天一到就覺得「實驗訊號不佳」而切換方向，你只會收穫一連串淺層體驗，永遠跨越不了真正的門檻。
2. **「保留隨時退出權」本身會削弱投入深度**：當大腦知道這只是個 10 天試水溫的實驗，它就不會動員全部資源去硬啃最難的骨頭。

**正面回應**：這個反方精準標出了微小實驗的**任務定位**——**微小實驗是用來在「方向未知、資訊極少」時低成本排除顯而易見的錯誤方向，而不是用來取代「方向已確認後的長期深耕」**。當一個 14 天實驗給出正向訊號（哪怕只是「做這件事時我沒有逃避，而且真的產生了具體產出」），你就必須主動結束「實驗模式」，切換到有承諾、能扛過前 60 天枯燥期的長期投入。

## 八、留給讀者的幾個問題

1. 你目前卡住最久、一直想做卻還沒開始的那件事，是因為它真的很難，還是因為你心裡默默綁了「史詩腳本」，覺得一開始就得做得夠大夠完美？
2. 如果把你現在最焦慮的一個年度目標，改寫成一個「未來 14 天、只看行動不看結果」的 PACT，那句話會怎麼寫？
3. 在你的人生或職涯裡，哪些領域現在最需要**探索（小實驗）**，而哪些領域其實已經選對了方向、現在最需要的是**停止試探、安靜深耕（利用）**？

**延伸思考**：關於在大型工程中如何切分「便宜探索」與「不可逆重投入」，見[《超級專案管理》與方案設計的前瞻滯後](https://d94807974-commits.github.io/posts/solution-design-foresight-lag-how-big-things-get-done/)；關於為什麼精要主義不能用在還沒試錯的探索期，見[《精要主義》與《輕鬆主義》綜合筆記](https://d94807974-commits.github.io/posts/essentialism-effortless-integrated-notes/)。

## 參考資料

- Penguin Random House, *Tiny Experiments: How to Live Freely in a Goal-Obsessed World* (Anne-Laure Le Cunff, Mar 4, 2025, ISBN 9780593715130) 官方介紹：https://www.penguinrandomhouse.com/books/737291/tiny-experiments-by-anne-laure-le-cunff/9780593715130/
- Ness Labs, *Tiny Experiments* Experimentalist Toolkit（Pact / Act / React / Impact 框架）：https://nesslabs.com/toolkit
- Ness Labs, *Tiny Experiments* Discussion Guide（PACT 定義）：https://nesslabs.com/discussion-guide
- Anne-Laure Le Cunff, "SMART goals are not so smart: make a PACT instead", Ness Labs：https://nesslabs.com/smart-goals-pact
- Anne-Laure Le Cunff, "How to overwrite your cognitive scripts", Ness Labs：https://nesslabs.com/cognitive-scripts
- Anne-Laure Le Cunff, "Plus Minus Next journaling", Ness Labs：https://nesslabs.com/plus-minus-next
- Phillippa Lally, Cornelia H. M. van Jaarsveld, Henry W. W. Potts, & Jane Wardle, "How are habits formed: Modelling habit formation in the real world", *European Journal of Social Psychology*, 2010; 40(6):998–1009（Wiley DOI）：https://doi.org/10.1002/ejsp.674
- Ben Singh, et al., "Time to Form a Habit: A Systematic Review and Meta-Analysis of Health Behaviour Habit Formation and Its Determinants", *Healthcare*, 2024（PubMed 摘要，20 項研究、N = 2,601，中位數 59–66 天、平均 106–154 天）：https://pubmed.ncbi.nlm.nih.gov/39685110/
- PubMed 42053513, "What Makes a Habit? Investigating Potential Determinants of Habit Formation"（2026，6 個月縱貫預註冊再分析，N = 254，識別形成／退化雙軌跡與六大決定因子）：https://pubmed.ncbi.nlm.nih.gov/42053513/
- PubMed 38787601, "Digital Behavior Change Intervention Designs for Habit Formation: Systematic Review"（2024，數位行為改變與習慣養成系統綜述）：https://pubmed.ncbi.nlm.nih.gov/38787601/
- LA Bourgeois, "Tiny Experiments: A Review and Interview with Anne-Laure Le Cunff", *Writer's Fun Zone*（2025-06-27 書評與作者訪談）：https://writersfunzone.com/blog/2025/06/27/tiny-experiments-a-review-and-interview-with-anne-laure-le-cunff-by-la-bourgeois/
- HyperWeb, "Book Review: Tiny Experiments by Anne-Laure Le Cunff"（2025 書評）：https://hyperweb.com.au/book-review-tiny-experiments-by-anne-laure-le-cunff/

