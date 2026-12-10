---
name: academic-writing
description: "學術論文寫作的順序與結構紀律，適用任何學科（哲學、實證科學、數學）。寫或修訂期刊論文時使用——這句用到的術語、符號、原則後面才定義、「見第六節」到底算預告還是前向引用、引言最後的導覽段可不可以指向後文、先陳述主張再把論證放到後面行不行、定義寫在前面但內容要到後面才給、要把段落搬前搬後。Use when writing or revising a scholarly article in any discipline and a sentence leans on a term, symbol, principle, number or quotation given only later, or when deciding whether a forward pointer is a roadmap, a promissory note, or a defect. Covers no forward dependence and the rule that each element (an example, a finding, a quotation) appears only after the question it answers (generalizing mathematical-writing's A4 and A5 beyond formal mathematics). 也用於：開場就丟出案例或結果讀起來突兀、例子擺在哪裡、段落之間缺承接；引用文獻放在哪裡、介紹一個估計量或方法時要不要順便交代出處與性質、文獻回顧要不要獨立成節；引言裡可不可以先講自己的結果、結果會不會太早揭露、研究問題之前可以放什麼；講文獻時把幾篇的結果接起來推出結論算不算已知、文獻的問題要不要在開頭點出來、能不能在開頭順手補上文獻沒證的一步；寫別人沒做到的事語氣會不會太衝、證明放附錄還是補充材料、引用要不要附頁數；段落開頭用問句帶出下一步、自問自答、設問句要不要改成直述句；這句的主詞是誰、「the discrimination」是哪個模型的、被動句沒說誰做的、分詞片語開頭不知道在講誰；要不要在前面先提醒後面某一節會做什麼、「we return to this in Section 7」該不該留。也是 mathematical-writing 的父領域。"
argument-hint: "[自然語言 | axiom-ID]（裸呼叫＝載入本域待命）"
---

# academic-writing（公理域的觸發面）

本 skill 是 `academic-writing` 公理域的**自動觸發面**，不是它的內容。公理本體、路由、呈現契約、data-guard 全部由 `axiom-based` 負責——本檔刻意不複製那些規則，因為凍結的副本必然 drift。

## 做法

碰到本域主題時，載入 `axiom-based` 並限定在本域內解析：

```
Skill(skill="che-axiom-systems:axiom-based", args="academic-writing: <查詢>")
```

`axiom-based` 的 domain-hint shape 會直接命中本域；之後的搜尋策略、呈現格式、以及「無足夠相關公理時不製造雜訊」都由它的契約決定，本檔不重述（該契約對顯式呼叫與隱式觸發的模板不同，寫死在這裡必然與它分岔）。

## 本域現有條目（供判斷相關性，非權威內容）

| ID | 一句話 |
|----|--------|
| `A1_no_forward_dependence` | 一句話只能依賴讀者已讀過的術語、符號、定義、原則、結果、數字、引文；往後指只有兩種合法情形（導覽、預告後證），封閉列舉；修法是重排不是刪除。推廣 `mathematical-writing` 的 `A4_reading_order_dependence` |
| `A2_motivated_by_prefix` | 文章依序閱讀，不只是對錯：例子、定義、圖表、結果、引文要在讀者已經有它回答的問題之後才出現；開場就丟出案例或結果會破壞 flow，修法是重排或補承接句（A1 管依賴什麼、A2 管何時出現）。推廣 `mathematical-writing` 的 `A5_motivated_by_prefix` |
| `A3_literature_at_introduction` | 從文獻借來的對象（估計量、方法、模型、量表、資料集、定理）第一次介紹時，同一處附一兩句文獻：出處與文章依賴的性質（關鍵性質第一次就交代）；大範圍回顧放在後面專門的章節；這一兩句只能寫原文說過的話 |
| `A4_own_results_after_question` | 引言在提出研究問題之前，只寫已知的事（附引用）、定義與情境、還不知道的事；文章自己證明、算出或發現的結果放在問題之後。兩種不算（封閉列舉）：只呈現情境、不說答案方向的示例數值，以及只說在哪裡處理的導覽。引言沒有研究問題句（開頭就陳述主要定理的寫法）時不適用 |
| `A5_gap_stated_before_question` | 引言在研究問題之前的兩項義務：講到文獻時不走自己的一步（把已引結果接起來、往前推、替被引的論證補步驟，封閉列舉三種），標明是自己的也不行，那一步放到問題之後；文章若說某個性質的出處撐不住，引言第一次依賴它之前就要說，研究問題也不預設它。寫出缺口仍是 A4 的 gap，本條不另訂。收窄 A3 在研究問題之前的「標成自己的」選項（記在 A3 的 narrowed_by） |
| `A6_technical_detail_where_used` | 引言不放核心用不到的技術細節（封閉列舉六種：結果的條件、來源怎麼證的、推導或證明步驟、公式、記號與縮寫、本文計算的設定）。核心是內容不是句子：研究問題、缺口與出處失效、本文貢獻、A3 的出處與關鍵性質；把細節寫進核心句子不會讓它變成需要。拿出引言的細節放哪由 A1 管：後面用到就在用到之前給。豁免：問題所談物件的定義、忠實轉述必須保留的最小一組條件（合起來判斷，多留的不豁免）、引用的定位、A5 要求的失效陳述 |
| `A7_omission_stated_neutrally` | 說別人的著作沒做到的事，事實照寫，用中性（只描述它涵蓋什麼、不涵蓋什麼）或讓步（先說它做到什麼、為什麼這個範圍合它的目的）兩種寫法之一（封閉列舉），不寫成對方的過失。例外：具體的錯誤（引用不支持、證明的步驟不成立或漏了它宣稱涵蓋的情形、數值或結果錯）可以直說，但要給位置（照 A9 印：編號，或引出原文附頁碼）與證據 |
| `A8_appendix_read_supplement_lookup` | 附錄是要讓人讀的，補充材料是查詢用的：有主張靠它支撐的（證明、推導、證明用到的引理與定義、結果被引用的程序設計）放附錄；只為查詢或重現的（程式與說明、重現步驟與設定、完整的表、資料檔）放補充材料。判準是「有沒有主張靠它」，上面的種類只是判準的應用；邊界四種，含期刊沒有補充材料時放有永久識別碼的公開封存 |
| `A9_cite_work_locator_when_needed` | 引用以整篇著作為單位（作者、年份）；只有四種情形印出定位（封閉列舉）：直接引文印頁碼、編號的結果／方程式／表／圖印編號、書或專著型報告的章節印編號、書中沒有編號可指的段落印頁碼。轉述期刊文章不印頁碼。查核不放寬：每個主張仍對全文查核，頁碼記在稿件的查核紀錄裡，不印在引用上 |
| `A10_no_self_answered_question` | 正文裡作者不自己提問、接著自己回答（「這些機率從哪個模型來？模型是……」）。問句原本做的事（照 A2 引出下一個元素的需要）改用直述句做；只刪掉問句、不補上直述句會違反 A2。留下三種問句（封閉列舉）：引言提出研究問題的那一處、引自文獻或研究材料的問句、文章明說不回答的問題。間接問句與標題不在範圍內 |
| `A11_bearer_named` | 句子要說出它講的是誰的、什麼被怎樣、誰做的。三種位置（封閉列舉）：關係名詞的所有者（the bias、the discrimination 是誰的）、沒有自己主詞的動詞片語與名詞化（written as、after adjustment：什麼被寫成、被調整）、沒有施事者的被動（is assumed：誰假設）。只有兩種情況可以不寫：這一句與前一句裡恰好只有一個候選，或前文已明定慣例。代名詞指涉不明歸所用的格式規範（本 plugin 是 apa7-style） |
| `A12_forward_pointer_only_when_needed` | 指向較遠後文的句子（「第 5 節會把一般情形化約成……，那一節用……」）只在兩處寫（封閉列舉）：文章的章節導覽或一節開頭的組織說明；或這裡需要它：刪掉之後，這裡的某個主張沒有依據、某個選擇沒有理由、或剛提出的情況沒有交代。其餘的留給後面那一節在用到的地方自己說。刪之前要確認後面那一節真的有說。「遠」指不是本單元也不是下一個單元 |

### 涵蓋（數字由 CI 重算，勿手改）

- `academic_writing_axioms.yaml` · id · 篩選 `-` — 共 **12** 條，上表 **12** 條，未列 **0** 條

每行的意思：`路徑` · 條目層級（`id`／`h2`–`h4`）· 篩選正規式（`-` ＝不篩）— 該檔符合條件的條目**共** N 條、**上表**列 M 條、**未列** N−M 條。`.github/workflows/validate.yml` 會重算這三個數並比對：**刪掉表中一列、少算一條、或把某列歸給錯的檔案，都會紅燈**。

權威內容以上方涵蓋段所列的檔案為準；上表已完整收錄，但只是 one-liner 摘要，不可用於引用。新增公理後**本表要同步**（與 INDEX、TOPICS、domain.yaml 同批）。

## 邊界

| 不屬於本域 | 去處 |
|-----------|------|
| 數學陳述該放 theorem 還是 remark、正式數學散文的定理架構、符號何時引入與怎麼引入。它是本域的**子領域**（cross-domain-principles.md 第 7 條的修正）：本域公理對數學文章照樣適用，那裡只放較窄的規則；本域 A1、A2 推廣它的 A4、A5 | `mathematical-writing` |
| APA 引用與格式（含何時用條列；本域 A9 只管印不印定位，格式本身在那裡） | `apa7-style` |
| 口頭報告、投影片、講稿 | `academic-presentation` |
| 專案資料夾怎麼管：references 放哪些全文、數字的來源紀錄、原始資料、什麼不能推上 remote | `academic-project` |
| 私人筆記 | `note-writing` |
