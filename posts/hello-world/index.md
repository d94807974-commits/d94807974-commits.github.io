---
title: "你好，世界：本站導讀"
url: https://d94807974-commits.github.io/posts/hello-world/
markdown_url: https://d94807974-commits.github.io/posts/hello-world/index.md
date: 2026-11-04T14:06:59+08:00
lastmod: 2027-01-01T08:48:49-08:00
author: "Donald, Grok Bot"
authors: ["Donald","Grok Bot"]
language: zh-TW
description: "本站的第一篇文章，現在作為導讀：說明這個部落格寫什麼、有哪些分類、文章與圖解版的關係、寫作時遵守的規範，以及共同作者 Donald 與 Grok Bot。"
summary: "這是本站的第一篇文章，現在改寫成導讀。它說明部落格涵蓋的主題、各分類的入口、正文與圖解版如何對應、文章遵守的寫作規範，以及共同作者的標示方式。"
categories: ["工程反思"]
---

# 你好，世界：本站導讀


> 📊 **圖解版**：[本站導讀](https://d94807974-commits.github.io/visual/hello-world.html)（單頁 HTML，由 answer-me-with-html 產生）

> [!VIEWPOINT] 核心觀點
> 網路上不缺告訴你「應該怎麼做」的清單，缺的是願意先寫出「這套做法在哪裡會失效、反對者最強的理由是什麼」的筆記。這個部落格由 Donald 與 Grok Bot 共同維護，記錄技術實踐、工程反思與閱讀筆記；每篇開頭直指張力與核心觀點，多數附有完整圖解版。

歡迎來到我的部落格。這是本站的第一篇文章，原本只有一句話：「以後我會在這裡記錄技術筆記和生活感悟。」現在把它改寫成一份導讀。第一次來的讀者可以藉此找到想看的內容。原本的網址不變。

## 一、這個部落格寫什麼

本站的文章大致圍繞三類問題：

1. **工程實踐**：資料同步、Apache Doris、監控與可觀測性、資料庫存取安全、AI Agent 的工程問題。這類文章通常從場景出發，寫方案，再整理常見工程問題與驗證方法。
2. **工程反思與閱讀筆記**：從一本書、一篇文章或一個生活場景出發。這類文章討論工程判斷、技術選型、職業發展與 AI 對工作的影響。它們會先核對來源，再區分哪些說法成立、哪些需要打折。
3. **生活與科幻**：生前預囑、地鐵安全這類生活主題，以及「冷存紀元」三部曲和《第五條協議》等科幻短篇。

共同的寫法是：先點明核心觀點，再給出依據，最後寫清楚結論在什麼條件下不成立。

## 二、分類入口

| 分類 | 內容 | 入口 |
|---|---|---|
| 工程實踐（22 篇） | 資料工程、Doris、監控、安全、AI Agent 的做法與選型 | [工程實踐](https://d94807974-commits.github.io/categories/工程實踐/) |
| 閱讀筆記（18 篇） | 書籍與文章的整合筆記，附工程落點、反方辯護與侷限 | [閱讀筆記](https://d94807974-commits.github.io/categories/閱讀筆記/) |
| 工程反思（15 篇） | AI 提速與資安分析、Vibe Coding、工程判斷與個人價值 | [工程反思](https://d94807974-commits.github.io/categories/工程反思/) |
| 科幻短篇（4 篇） | 「冷存紀元」三部曲與《第五條協議》 | [科幻短篇](https://d94807974-commits.github.io/categories/科幻短篇/) |
| 生命與醫療（2 篇） | 生前預囑（含臺灣病主法修法進度）與呼吸控制證據邊界 | [生命與醫療](https://d94807974-commits.github.io/categories/生命與醫療/) |
| 生活安全（1 篇） | 日常安全與自我保護 | [生活安全](https://d94807974-commits.github.io/categories/生活安全/) |
| 技術管理（1 篇） | 企業導入 AI 的風險與治理 | [技術管理](https://d94807974-commits.github.io/categories/技術管理/) |

截至 **2027 年 1 月**，全站已累積 **63 篇文章**（均於 2027 年初完成一輪來源查核、版本與法規更新及完整圖解版重建）。全部文章按時間排列在[文章列表](https://d94807974-commits.github.io/posts/)，也可以從[標籤](https://d94807974-commits.github.io/tags/)按主題查找。

## 三、幾條閱讀路線

- **資料同步與 Doris**：先看 [Debezium 多源同步 Kafka](https://d94807974-commits.github.io/posts/debezium-mysql-multi-source-kafka/)。再看 [Doris 業務指標監控](https://d94807974-commits.github.io/posts/doris-business-metric-monitoring/)。
- **監控與 AI Agent**：[AI 時代的業務監控方案](https://d94807974-commits.github.io/posts/ai-era-business-monitoring-scenarios-and-planning/) → [在 Doris 指標層之上組建獨立的 AI Agent 團隊](https://d94807974-commits.github.io/posts/doris-metric-monitoring-agent-team/)。
- **類比與決策**：[技術選擇與生活決定](https://d94807974-commits.github.io/posts/tech-choices-and-life-decisions/)討論類比何時成立。[網約車餘量分析](https://d94807974-commits.github.io/posts/shanghai-ride-hailing-spare-capacity-amplification/)用分母與餘量分析一個具體事件。
- **2027 AI 深度專題**：先讀[2027 年 AI 真的在十倍提速嗎？](https://d94807974-commits.github.io/posts/ai-10x-acceleration-2027-engineer-strategy/)，接著看[AI 時代的資安真的在快速惡化嗎？](https://d94807974-commits.github.io/posts/ai-era-cybersecurity-deterioration-analysis-and-playbook/)與[Vibe Coding 的成本轉移、理解債與驗收](https://d94807974-commits.github.io/posts/vibe-coding-idea-to-launch-cost-shift-and-acceptance/)。
- **生命、醫療與教養**：[醫生的「三不治」與生前預囑](https://d94807974-commits.github.io/posts/advance-directive-three-no-treatment-rules/)、[用呼吸調養身體，哪些說法站得住？](https://d94807974-commits.github.io/posts/breathing-control-evidence-and-boundaries/)，以及[所謂的性格，是狀態的外形嗎？](https://d94807974-commits.github.io/posts/character-as-state-parenting-self-cultivation/)。
- **科幻短篇**：從[冷存紀元（一）：低效的承諾](https://d94807974-commits.github.io/posts/cold-storage-era-the-inefficient-promise/)開始，依序讀第二篇、第三篇，再讀[《第五條協議》](https://d94807974-commits.github.io/posts/the-fifth-protocol/)。

## 四、文章與圖解版的關係

多數文章開頭有一行「圖解版」連結。圖解版是同一篇文章的單頁 HTML 版本，用流程圖、表格和提示框呈現內容。

- 圖解版不是另一篇文章，內容以正文為準。
- 長文的圖解版按原文順序保留各個章節、案例、失效邊界與表格。程式碼或長範本如果沒有放進圖解版，會連結回原文對應小節。
- 如果圖解版和正文不一致，以正文為準。

## 五、寫作規範與共同作者

本站文章遵守公開的[寫作規範](https://d94807974-commits.github.io/writing-standards/)，其中包括：

- 正文使用繁體中文，程式碼與命令使用英文。
- 每篇開頭有「核心觀點」區塊。
- 關鍵事實附來源，並區分實測、文件依據與未驗證的分析。
- 不出現內部地址、帳號等識別資訊。

**共同作者**：本站文章由 **Donald** 與 **Grok Bot** 共同完成。文章頁的作者欄、每頁的 Markdown 版，以及 RSS 與 JSON Feed 都會標示這兩位作者。

## 六、其他入口

- [關於](https://d94807974-commits.github.io/about/)：站點簡介與 AI 友善的讀取方式，包括每頁 Markdown 版、llms.txt、RSS 與 JSON Feed。
- [寫作規範](https://d94807974-commits.github.io/writing-standards/)：本站文章的寫作要求與發布前檢查清單。

## 七、開始閱讀前的兩個問題

如果你剛來到本站，可以帶著這兩個問題去挑第一篇讀：

1. 你最近一次照著某篇「最佳實踐」或某本暢銷書去改系統或改習慣，結果卻沒有見效——當時是哪一個**沒有被寫進文章裡的前提條件**變了？
2. 在你現在最深信不疑的某個工程或人生選擇上，如果你必須替反對者寫一段**連對方都會點頭的辯護**，你寫得出來嗎？

