# Domains INDEX

19 個內建公理化領域。每個領域的 `domain.yaml` manifest 是機器可讀的 source of truth；本表由 manifest 彙整。新增/修改領域後**四件套**同步：`domain.yaml` + 本表 + [`TOPICS.yaml`](TOPICS.yaml)（axiom-based 的路由層）+ `skills/<domain>/SKILL.md`（該域的自動觸發面，#29）。

| Domain | Parent | 描述 | Format | Maturity | Entry point |
|--------|--------|------|--------|----------|-------------|
| `academic-presentation` | — | 學術會議報告（投影片＋講稿）的建構與交付公理 | yaml | bootstrapped | `CLAUDE.md` |
| `academic-project` | — | 學術研究專案的管理（引用文獻的全文與正本、數字的來源紀錄、原始資料、不進 remote 的材料、封存、外部 repo 的角色、凍結的量測工具、改稿後編譯） | yaml | bootstrapped | `academic_project_axioms.yaml` |
<<<<<<< HEAD
| `academic-writing` | — | 學術論文寫作（任何學科的同儕讀者文章：論證的順序與結構；不前向依賴；每個元素由前文引出；文獻隨對象介紹、大範圍回顧放後；引言裡自己的結果在研究問題之後；研究問題之前寫出文獻的缺口、不用自己的推論補上；引言不放只有後面才用到的技術細節；指出別人沒做到的事用讓步或中性的陳述；附錄是要讀的、補充材料是查詢用的；引用以整篇著作為單位，只在讀者需要時印定位；正文不自問自答，需要用直述句說出。有公理的父領域：mathematical-writing 是它的子領域） | yaml | bootstrapped | `academic_writing_axioms.yaml` |
=======
| `academic-writing` | — | 學術論文寫作（任何學科的同儕讀者文章：論證的順序與結構；不前向依賴；每個元素由前文引出；文獻隨對象介紹、大範圍回顧放後；引言裡自己的結果在研究問題之後；研究問題之前寫出文獻的缺口、不用自己的推論補上；引言不放只有後面才用到的技術細節；指出別人沒做到的事用讓步或中性的陳述；附錄是要讀的、補充材料是查詢用的；引用以整篇著作為單位，只在讀者需要時印定位。有公理的父領域：mathematical-writing 是它的子領域） | yaml | bootstrapped | `academic_writing_axioms.yaml` |
>>>>>>> origin/main
| `apa7-style` | — | APA 第七版寫作與引用格式規範 | yaml | bootstrapped | `CLAUDE.md` |
| `asbe` | — | ASBE 方法論自身的公理化（self-bootstrap） | yaml | bootstrapped | `asbe_axioms_bootstrapped.yaml` |
| `decision-making` | — | 決策理論：效用、偏好與悖論 | markdown | legacy | `axiomatization_of_decision_making.md` |
| `information-theory` | — | 資訊理論：測度與不等式 | markdown | legacy | `axiomatization_of_information_theory.md` |
| `japanese-narrative` | — | 日本文學敘事構成（日文目錄體系） | freeform | legacy | `公理/INDEX.md` |
| `language-learning` | — | 語言習得模型與現象 | markdown | legacy | `axiomatization_of_language_learning.md` |
| `logic-and-language` | — | 邏輯系統與後設邏輯 | markdown | legacy | `axioms_of_logic.md` |
| `mathematical-education` | — | 數學教育：學習與教學兩個子領域的範圍與引用規則（父領域，不放公理） | markdown | legacy | `README.md` |
| `mathematical-learning` | `mathematical-education` | 數學學習：能力依賴與機率模型 | markdown | legacy | `axiomatization_of_mathematical_learning.md` |
| `mathematical-teaching` | `mathematical-education` | 數學教學：一堂課怎麼排、從哪裡開始 | yaml | bootstrapped | `mathematical_teaching_axioms.yaml` |
<<<<<<< HEAD
| `mathematical-writing` | `academic-writing` | 數學寫作（academic-writing 的子領域：父領域的公理照樣適用，本域只加較窄的規則。statement placement、修訂中的高度漂移、重置的引用前提、引用只向後、每個元素由前文引出、已有的結果要引用、符號在第一次需要的地方才出現、用同位語介紹符號、已經預告過的一節直接從數學開始） | yaml | bootstrapped | `mathematical_writing_axioms.yaml` |
=======
| `mathematical-writing` | `academic-writing` | 數學寫作（academic-writing 的子領域：父領域的公理照樣適用，本域只加較窄的規則。statement placement、修訂中的高度漂移、重置的引用前提、引用只向後、每個元素由前文引出、已有的結果要引用、符號在第一次需要的地方才出現、用同位語介紹符號） | yaml | bootstrapped | `mathematical_writing_axioms.yaml` |
>>>>>>> origin/main
| `musical-composition` | — | 音樂作曲與理論（日文） | freeform | legacy | `音楽作曲と理論の公理化.md` |
| `note-writing` | — | 筆記寫作原則 | markdown | legacy | `README.md` |
| `philosophy` | — | 哲學隨筆：他者作為起點 | freeform | legacy | `My Essey/…批判與重構.md` |
| `statistics` | — | 統計與資料科學 | markdown | legacy | `00_principles.md` |
| `weight-control` | — | 體重控制：質量守恆與碳平衡 | yaml | bootstrapped | `weight_control_axioms.yaml` |

## 欄位語意

- **Parent** — 所屬的父領域（manifest 的 `parent`，選填）；`—` 表示頂層領域。只有一層。父領域分兩種（第 7 條的 2026-12-08 修正，封閉列舉）：只劃定範圍、不放公理的（`mathematical-education`），以及自己有公理的（`academic-writing`）；後者的公理對子領域的對象一樣適用，子領域只加較窄的規則。同父的兄弟領域可在 `derives_from` 寫 `<domain>:<entry>` 互相引用，子領域也可以這樣引用自己的父領域；父領域不引用子領域（[`../foundations/cross-domain-principles.md`](../foundations/cross-domain-principles.md) 第 7 條，CI 檢查）
- **Format** — `yaml`：ASBE 結構化 schema，欄位級可驗證；`markdown`：散文公理；`freeform`：自訂體系
- **Maturity** — `bootstrapped`：validate 以 ERROR 級執行 A1–A5；`legacy`：缺欄位降級 WARNING
- 完整定義見 [`../templates/domain-manifest.yaml`](../templates/domain-manifest.yaml)
