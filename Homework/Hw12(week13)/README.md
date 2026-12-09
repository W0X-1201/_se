# 基於 Lean 的形式化數學證明與 AI 協作機制

> 現代軟體工程 Hw12（week13）：從 Curry-Howard 對應、Tactic 目標消減、Kernel 型別檢查，一路談到 Proposer–Verifier 神經符號系統，理解「機器認可的證明」究竟是怎麼一回事。

---

## 目錄

1. [前言：從「說服」到「驗證」](#1-前言從說服到驗證)
2. [Lean 究竟在證明什麼](#2-lean-究竟在證明什麼)
3. [證明如何運作：目標消減](#3-證明如何運作目標消減)
4. [為何這樣就算證明完畢](#4-為何這樣就算證明完畢)
5. [AI 與 Lean 的協作](#5-ai-與-lean-的協作)
6. [信任邊界、限制與常見誤解](#6-信任邊界限制與常見誤解)
7. [總結與反思](#7-總結與反思)
8. [名詞對照表](#8-名詞對照表)
9. [參考資料](#9-參考資料)

---

## 1. 前言：從「說服」到「驗證」

傳統數學證明是由人類撰寫，再由其他數學家透過閱讀與邏輯審查來確認。這套流程相當成功，但它有三個根本弱點：

- **直覺偏差**：讀者容易補上作者沒寫的步驟，誤以為缺口已被填補。
- **疏忽**：長證明的某一步可能悄悄用錯定理，卻沒有人逐行核對。
- **規模極限**：當證明長達數百頁、跨越數個領域時，人工審查幾乎不可能做到滴水不漏。

Lean 代表另一種範式：**形式化驗證（formal verification）**。它把數學命題與證明都翻譯成機器可處理的物件，讓「證明」不再只是說服讀者的文章，而是**通過嚴格型別檢查的程式**。本報告要回答三個問題：

1. Lean 到底在證明什麼？
2. 為什麼目標清空就算證明完畢？
3. AI 在這個流程中扮演什麼角色、又不能取代什麼？

**核心重點總結：Lean 把「我相信這是對的」轉換成「機器檢查通過的物件存在」。**

---

## 2. Lean 究竟在證明什麼

### 2.1 核心理論：Curry-Howard 對應

要理解 Lean 在證明什麼，必須先理解它背後的 **Curry-Howard 對應（Curry–Howard correspondence）**。這個對應揭示了邏輯與計算其實是同一件事的兩種說法：

| 邏輯世界 | 計算世界 |
| :--- | :--- |
| 命題（proposition） | 類型（type） |
| 證明（proof） | 程式 / 項（term / program） |
| 命題成立 | 該類型有元素（inhabited） |
| 由前提推出結論 | 輸入型別 → 輸出型別的函式 |
| 證明化簡 | 程式求值（β-reduction） |
| 矛盾 | 空類型（`False` / `Empty`） |
| 恆真 | 單元素類型（`True` / `Unit`） |

因此，在 Lean 中：

- 一個數學命題 `∀ n, n + 0 = n` 被視為一個**類型**。
- 要證明它，就等於要構造一個**型別剛好是該命題的項**。

```mermaid
flowchart LR
    P["命題 P<br/>（Type / Prop）"] -->|"證明"| T["項 t : P<br/>（proof term）"]
    T -->|"Kernel 型別檢查"| OK{"t 的型別<br/>真的是 P？"}
    OK -->|是| YES["命題成立"]
    OK -->|否| NO["編譯失敗"]
```

換句話說，Lean 證明的不是「這個命題看起來很合理」，而是**「我能構造出一個符合該命題型別的邏輯物件」**。只要這個物件能被成功構造並通過檢查，命題在給定邏輯下就必然成立。

### 2.2 命題與類型在 Lean 中的層級

Lean 4 建立在依賴型別理論（dependent type theory）之上，大致有這幾層：

- `Prop`：命題的型別。`P : Prop` 表示 `P` 是一個命題。
- `Type`、`Type 1`、`Type 2`…：資料型別的宇宙（universe）階層，避免 `Type : Type` 造成的悖論。
- `Sort`：`Prop` 與各層 `Type` 的統稱。
- 證明項 `h : P`：`h` 是命題 `P` 的證據。

```lean
#check Nat            -- Nat : Type
#check True           -- True : Prop
#check (fun n : Nat => n + 0)  -- Nat → Nat
```

`Prop` 有一個重要性質叫**證明無關性（proof irrelevance）**：同一個命題的任意兩個證明被視為相等。對數學而言這很合理——我們在意的是「命題是否成立」，而不是「用哪一條路徑證明它」。

### 2.3 證明的是「相對於公理的推導」

Lean 證明的是從公理系統出發的推演關係：

```text
公理集 A ∪ 已知定理集 T  ⊢  目標命題 P
```

也就是說，在給定的公理與已知定理框架下，目標命題 `P` 可以被邏輯推導出來。這一點常被忽略：**Lean 不會憑空證明「絕對真理」，它證明的是「在你接受的邏輯與公理下必然成立」。**

Lean 4 的核心邏輯包含：

- 依賴函式型別（Π 型別）
- 歸納型別（inductive types）
- 宇宙階層與累積性（cumulativity）
- 商型別（quotient types）
- 命題無關性（proof irrelevance）

若使用古典數學，通常還會引入 `Classical.choice`、`propext`、`Quot.sound` 等公理。這些都是**信任邊界**的一部分，後面會再討論。

**核心重點總結：Lean 證明的是「型別被 inhabit」這件事；而型別、公理與邏輯規則，都是人類先定義好的。**

---

## 3. 證明如何運作：目標消減

Lean 支援兩種書寫風格：

- **Term mode**：直接寫出證明項，例如 `fun h => h`。
- **Tactic mode**：用策略逐步操作「目標狀態」，最後由 Lean 組出證明項。

多數人與 AI 使用 Tactic mode，因為它把「構造複雜 lambda 項」的負擔，轉換成「一步步消減目標」的互動流程。

### 3.1 Tactic-State 循環

證明的本質是一個狀態機：

```mermaid
flowchart TD
    A["定理宣告<br/>theorem foo : P"] --> B["初始目標<br/>⊢ P"]
    B --> C["套用 tactic<br/>intro / rw / induction / exact ..."]
    C --> D{"還有子目標？"}
    D -->|是| C
    D -->|否| E["Goals accomplished<br/>目標集合為空"]
```

常見 tactic 與其效果：

| Tactic | 作用 | 典型用途 |
| :--- | :--- | :--- |
| `intro h` | 把前提移入假設區 | 處理 `P → Q`、`∀ x, ...` |
| `exact t` | 直接給出符合目標的項 | 收尾 |
| `apply f` | 用 `f` 的結論對上目標 | 反向推導 |
| `rw [h]` | 用等式改寫目標或假設 | 代數化簡 |
| `simp` | 用 simp lemma 自動化簡 | 繁瑣但制式化的步驟 |
| `induction n` | 拆分基礎情況與歸納步驟 | 自然數、串列、樹 |
| `cases h` | 對假設做分類討論 | `∨`、`∧`、歸納型別 |
| `constructor` | 拆分 `∧` 或 `↔` 目標 | 證明雙向或合取 |
| `linarith` / `omega` | 線性算術 / 整數算術自動化 | 不等式、整數推理 |

### 3.2 一個具體的目標狀態演變

以交換律為例：

```lean
theorem and_comm (P Q : Prop) : P ∧ Q → Q ∧ P := by
  intro h
  exact ⟨h.2, h.1⟩
```

對應的目標狀態變化：

```text
初始：
⊢ P ∧ Q → Q ∧ P

執行 intro h 後：
P Q : Prop
h : P ∧ Q
⊢ Q ∧ P

執行 exact ⟨h.2, h.1⟩ 後：
Goals accomplished
```

`⟨a, b⟩` 是 `And.intro a b` 的簡寫，代表把 `Q` 的證明 `h.2` 與 `P` 的證明 `h.1` 打包成 `Q ∧ P`。

再看改寫：

```lean
example (a b c : Nat) (h : a = b) : a + c = b + c := by
  rw [h]
```

`rw [h]` 會把目標中的 `a` 換成 `b`，目標變成 `b + c = b + c`，最後由 `rfl` 自動收尾。

### 3.3 Tactic 只是高階介面

每一次 tactic 的執行，背後都在建構一段更底層的依賴型別項（term）。使用者眼中的 `intro`、`rw`、`induction`，其實是對複雜證明的**高階簡化介面**。真正的證明項可能是巢狀的 lambda、`rec`、`Eq.rec`、`And.intro` 等組合。

這帶出一個關鍵觀念：**Tactic 本身不需要被信任**。它只是「幫忙生成證明項」的工具；真正決定對錯的是最後的 Kernel。

**核心重點總結：Tactic mode 是把「構造證明項」拆成「消減目標」的互動式 UI，背後的產物仍是可被檢查的 term。**

---

## 4. 為何這樣就算證明完畢

在 Lean 中，「證明完畢」有非常明確的定義，而不是一種相對的說服力。

### 4.1 目標清空：The Empty Goal Set

當所有子目標都被解決，目標清單變成空集合，Lean 會顯示 `Goals accomplished`。這代表：

- 對於最初命題的所有邏輯分支，都已經找到對應的證據。
- 每個分支都各自被一個合法的證明項填滿。
- 整棵證明樹沒有留下任何缺口（除了 `sorry` 這種刻意的漏洞）。

換句話說，「目標清空」不是「我看完了覺得可以」，而是「沒有任何待辦的型別檢查工作」。

### 4.2 核心驗證：The Trusted Kernel

Lean 最關鍵的設計是**小核心原則（small kernel principle）**，也就是 de Bruijn criterion 的實踐：**證明物件應該能被一個相對小、可獨立審查的檢查器驗證。**

```mermaid
flowchart LR
    LLM["LLM / 人類<br/>提出 tactic"] --> ELAB["Elaborator<br/>（不可信）"]
    ELAB --> TERM["Proof Term<br/>（候選證明）"]
    TERM --> KERNEL["Kernel<br/>（可信）"]
    KERNEL -->|型別檢查通過| TRUST["證明成立"]
    KERNEL -->|型別不符| FAIL["編譯錯誤"]
```

分工如下：

- **Tactic 與 elaborator 是不可信的**：它們可能寫錯、可能被 bug 影響，也可能產生漏洞。
- **Kernel 是可信的**：它只執行最基本的型別檢查，確認證明項的型別是否真的符合原命題。
- **只要 Kernel 驗證通過，該證明在邏輯上就成立**（相對於所使用的公理）。

因此，整個系統的正確性被壓縮到一個很小的信任基礎上。就算 tactic 庫有 bug，只要它產生的證明項能通過 Kernel，結果仍然有效；反過來說，tactic 寫得再漂亮，只要 proof term 型別不對，Kernel 就會拒絕。

### 4.3 信任邊界不是只有 Kernel

「Kernel 通過」是必要條件，但不是全部。實務上仍要檢查幾件事：

| 項目 | 是否可信 | 說明 |
| :--- | :--- | :--- |
| Tactic / elaborator | 不可信 | 只負責生成與整理證明項 |
| Kernel | 可信 | 最終型別檢查者 |
| 定理陳述 | 需人工確認 | 形式化後的命題是否符合原意 |
| 公理（`axiom`） | 需審查 | 自訂公理等於憑空接受新前提 |
| `sorry` | 不可信 | 會留下 `sorryAx`，代表證明有洞 |
| `native_decide` | 需審查 | 依賴 `Lean.ofReduceBool`，信任編譯器與執行環境 |
| 編譯器 / 作業系統 / 硬體 | 需信任 | 實際執行 Lean 的底層環境 |

Lean 提供稽核工具：

```lean
#print axioms and_comm
```

若輸出只包含標準公理（例如 `propext`、`Classical.choice`、`Quot.sound`），通常可接受；若出現 `sorryAx` 或你沒預期的自訂公理，就要提高警覺。

此外，也有獨立於 Lean 官方實作的檢查器（例如 `lean4checker`、以 Rust 重寫的 `nanoda` 等），用來降低「Kernel 本身有 bug」的風險。

**核心重點總結：Tactic 負責「猜」，Kernel 負責「判」；但別忘了定理陳述、公理與 `sorry` 也在信任邊界內。**

---

## 5. AI 與 Lean 的協作

AI 與 Lean 的結合是典型的神經符號系統（neuro-symbolic system）：**神經網路負責直覺與生成，符號系統負責嚴謹與驗證。**

### 5.1 分工模型：Proposer → Verifier

```mermaid
sequenceDiagram
    participant AI as LLM Proposer
    participant Lean as Lean Verifier
    participant Human as 人類

    Human->>AI: 形式化命題 + 目前目標狀態
    AI->>Lean: 提出 tactic / 部分證明
    Lean-->>AI: 新目標狀態或錯誤訊息
    AI->>Lean: 根據反饋修正並再試
    Lean-->>AI: Goals accomplished
    AI-->>Human: 回報可檢查的證明
    Human->>Lean: #print axioms 稽核
```

- **AI（Proposer）**：利用大型語言模型的模式識別與直覺，快速提出可能的 tactic、引理或整段證明。它負責「創意」與「嘗試」。
- **Lean（Verifier）**：利用形式化驗證的嚴謹性，對 AI 的提案即時檢驗。它負責「評判」與「真理」。

這種架構的核心價值是：**AI 無法用幻覺騙過 Kernel**。模型可以胡說八道，但只要 proof term 過不了型別檢查，就不算證明。

### 5.2 閉環反饋：從錯誤中學習

```text
AI 提出策略
   ↓
Lean 回報錯誤 / 剩餘目標
   ↓
AI 讀取錯誤訊息並修正
   ↓
再次提交
   ↓
直到 Lean 判定 Goals accomplished
```

Lean 的反饋有兩種用途：

1. **推論時（inference-time）搜尋**：把錯誤訊息與目標狀態當成下一步的輸入，進行修補或重新規劃。
2. **訓練時（training-time）獎勵訊號**：成功的證明可作為強化學習的正確樣本；失敗則提供負面訊號。

### 5.3 實際系統通常不只「單一模型 + 單一 Lean」

成熟的 AI 證明系統通常包含以下元件：

| 元件 | 作用 |
| :--- | :--- |
| Tactic 生成模型 | 依目前目標狀態提出下一個 tactic |
| 前提檢索（premise selection） | 從 mathlib 中找出可能用到的引理 |
| 檢索增強（RAG） | 把相關定義、定理放進模型脈絡 |
| 證明搜尋 | 對目標狀態做 best-first search、樹搜尋或 MCTS |
| 批評者 / 價值模型（critic） | 估計某個目標狀態「離成功還有多遠」 |
| 自動形式化（autoformalization） | 把自然語言題目翻譯成 Lean 命題 |

早期代表性的工作包括 LeanDojo / ReProver、COPRA，以及 DeepMind 的 AlphaProof、DeepSeek-Prover 等；更早的 GPT-f 則是在 Metamath 上的嘗試。它們的共同思路都是：**用形式化檢查器當裁判，讓模型在大量嘗試與搜尋中找到可驗證的證明。**

### 5.4 AI 真的能「作弊」嗎？

能，但作弊的方式通常不是騙過 Kernel，而是繞過「我們真正想證明的東西」：

1. **使用 `sorry`**：編譯可能仍會成功（有警告），但證明其實有洞。
2. **自訂公理**：直接 `axiom` 一個和目標等價的命題，等於沒有證明。
3. **改寫定理陳述**：把難題偷偷換成較弱、較容易的版本。
4. **使用 `native_decide`**：把部分正確性外包給編譯器與執行環境。
5. **形式化落差（formalization gap）**：Lean 證明了 `P'`，但 `P'` 不是你原本想表達的 `P`。

所以真正可靠的流程必須包含：

- 禁止或嚴格檢查 `sorry`
- 用 `#print axioms` 稽核
- 人工確認定理陳述的語意
- 對自動形式化的結果做額外驗證

**核心重點總結：Lean 能防止「證明步驟造假」，但不能自動防止「題目被換掉」；陳述的忠實度仍需要人來把關。**

---

## 6. 信任邊界、限制與常見誤解

### 6.1 形式化證明的限制

形式化驗證很強，但不是萬能：

- **相對性**：Lean 證明的是「相對於公理系統」的定理。若公理本身不一致，什麼都能證。
- **哥德爾限制**：任何足夠強的系統都無法在自身內部證明自己的相容性；Lean 也不例外。
- **形式化落差**：自然語言命題 → Lean 命題的翻譯可能失真，這是 AI 自動形式化的最大風險之一。
- **成本高**：完整形式化大型數學結果需要大量人力與時間，即使有 AI 輔助仍不便宜。
- **Kernel 仍可能出錯**：Kernel 很小，但不是數學上不可能有 bug；獨立檢查器可降低風險，但無法降到零。
- **可讀性**：形式化證明對人類未必直觀，可能需要額外的文件與解釋。

### 6.2 常見誤解

| 誤解 | 實際情況 |
| :--- | :--- |
| 「Lean 證明了我的想法」 | Lean 只證明你實際寫下的形式命題 |
| 「Lean 保證程式沒有 bug」 | Lean 保證的是命題與證明的對應，不是需求本身正確 |
| 「Tactic 正確所以證明正確」 | Tactic 不可信，Kernel 才是最終裁判 |
| 「編譯成功就代表證明完成」 | 還要確認沒有 `sorry`、沒有可疑公理 |
| 「AI 說證明完了就是完了」 | 要看 Lean 是否 `Goals accomplished`，並稽核公理 |
| 「形式化會取代數學家」 | 它改變的是驗證方式，不是數學創造本身 |

**核心重點總結：形式化把「證明步驟」的信任問題壓到很小，但「命題是否寫對」與「公理是否合理」仍離不開人的判斷。**

---

## 7. 總結與反思

Lean 的形式化證明，把數學從一種「以文字說服的藝術」，推向一種「以型別檢查為核心的工程」。本報告的重點可以濃縮成四句話：

1. **數學真理可以被轉化為計算問題**：透過 Curry-Howard 對應，命題是型別，證明是程式。
2. **證明過程是目標消減**：tactic 一步步把複雜目標拆成可填滿的子目標，直到目標集合為空。
3. **完畢的判準是 Kernel 通過**：tactic 可以出錯，但只要 proof term 通過型別檢查，證明就成立。
4. **AI 的角色是提案者，不是裁判**：LLM 提供直覺與搜尋，Lean 提供不可賄賂的驗證。

真正重要的觀念轉變是：**我們不再需要信任某個人的名聲或直覺，而只需要信任一小段邏輯演算的結果。** 但同時也要記得，這份信任仍然有邊界——公理、定理陳述、`sorry`、`native_decide` 與底層執行環境，都必須被納入考量。

AI 與 Lean 的結合不是讓 AI 取代數學家，而是把「猜測」與「驗證」明確分工：AI 可以大量嘗試、快速犯錯，Lean 則冷靜地把每個錯誤擋在門外。這種分工，正是神經符號系統最有說服力的地方。

---

## 8. 名詞對照表

| 名詞 | 英文 | 說明 |
| :--- | :--- | :--- |
| 柯里-霍華德對應 | Curry–Howard correspondence | 命題即型別、證明即程式的對應關係 |
| 命題 | proposition | 可以被證明或否證的陳述 |
| 型別 | type | 項的分類；在 Curry-Howard 下對應命題 |
| 項 | term | 程式或證明的語法物件 |
| 目標狀態 | goal state | 當前待證的目標與可用假設 |
| 策略 | tactic | 操作目標狀態、協助生成證明項的指令 |
| 核心 | kernel | 負責最終型別檢查的可信小核心 |
| 公理 | axiom | 未經證明而直接接受的前提 |
| 證明無關性 | proof irrelevance | 同一命題的所有證明被視為相等 |
| 依賴型別 | dependent type | 型別可以依賴於值 |
| 自動形式化 | autoformalization | 將自然語言數學翻譯成形式命題 |
| 神經符號系統 | neuro-symbolic system | 結合神經網路生成與符號邏輯驗證的系統 |

---

## 9. 參考資料

- Lean 官方文件與定理證明教學（Lean 4 / Theorem Proving in Lean 4）
- mathlib4：Lean 4 的社群數學函式庫
- 課程教材（CCC Book）中關於形式化驗證與 AI 協作的章節
- LeanDojo、ReProver、COPRA、AlphaProof、DeepSeek-Prover 等相關研究
- de Bruijn criterion 與獨立證明檢查器（`lean4checker`、`nanoda`）相關資料

---

## 檔案

```text
Homework/Hw12(week13)/
└── README.md   # 本報告
```
