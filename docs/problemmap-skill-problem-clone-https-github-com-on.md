# ProblemMap Skill 化與 `evolve` 整合研究

## Executive Summary

我已將 [onestardao/WFGY](https://github.com/onestardao/WFGY) 的 `ProblemMap` 內容 clone 到本地 `'/home/paul_chen/prj_pri/problemmap/WFGY'`，目前檢視的版本是 commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`。從內容結構來看，`ProblemMap` 並不是單一 prompt，而是至少包含 `Problem Map 1.0` 的 16 個穩定編號故障語彙、`Problem Map 3.0` 的 Atlas/Adapter/Router、Casebook 教學層，以及 GlobalFixMap 修復路由層的多層系統。[^1][^2][^3][^4]

因此，若要把 ProblemMap 做成 skill 而**不失去原本功能**，最佳做法不是把整包文檔塞進一個超長 system prompt，也不是直接把它硬合進 `evolve`。比較穩的方案是：做一個獨立的 `problemmap` skill，採用 **dual-lens** 診斷輸出：同時保留 `Problem Map 1.0` 的穩定編號映射，以及 `Atlas` 的 route-first 結構化診斷欄位。[^1][^3][^5][^6][^7]

`evolve` 目前已經有完整的 self-maintenance 管線：它會掃描 session 事件、生成 insights 與 lesson、做 proposal decision，並把通過的規則回寫到 `.agents/AGENTS.md` 或指定 skill 的 managed 區塊。問題是，它目前看到的 mostly 是通用事件（例如 `wrong_approach`、`misunderstood_request`、`buggy_code`），而不是 ProblemMap 這種語義層級的故障分類。[^8][^9][^10][^11][^12][^13]

所以最有價值的整合方式是：**用 ProblemMap skill 做 session postmortem / debug routing，再把診斷結果轉成可學習的 experience artifact，最後交給 `evolve` 累積到 `problemmap` skill 的 managed knowledge 區塊**。這樣既保留 ProblemMap 的原始診斷能力，也讓 `evolve` 真正從 session failure 中長出可重用經驗。[^6][^7][^8][^11][^13]

## Architecture / System Overview

```text
Codex sessions (.jsonl) / tool logs / user complaint
                │
                ▼
     ┌─────────────────────────────┐
     │  ProblemMap session bridge  │
     │  - 抽取 failure-bearing case │
     │  - 整理 expected/actual     │
     │  - 保留關鍵 tool output      │
     └──────────────┬──────────────┘
                    │
                    ▼
        ┌──────────────────────────┐
        │  problemmap skill        │
        │  Default: Strict Routing │
        │  Output: dual lens       │
        │  - PM1 candidate numbers │
        │  - Atlas route diagnosis │
        └──────────────┬───────────┘
                       │
       ┌───────────────┴────────────────┐
       ▼                                ▼
GlobalFixMap page routing         Experience artifact
(family + page + minimal fix)     (event_type + reason + evidence)
       │                                │
       └───────────────┬────────────────┘
                       ▼
        .agents/routing/session-topic-routing.json
                       ▼
           evolve / self_evolve_cycle.py
                       ▼
  insights + lesson + decision + integration reports
                       ▼
 .agents/AGENTS.md + .agents/skills/custom/problemmap/SKILL.md
``` 

這個架構的核心分工很清楚：ProblemMap 負責「把錯誤說對」，`evolve` 負責「把重複出現的錯誤轉成可持續保留的經驗」。兩者的邊界若維持乾淨，系統會比「把診斷器和學習器強行混成一顆 skill」更穩。[^3][^5][^8][^13]

## Component 1: ProblemMap 真正包含哪些不可丟失的功能

### 1.1 Problem Map 1.0 是穩定語彙層，不是可隨意重寫的摘要

`Problem Map 1.0` 的 master page 把 16 個 failure modes 明確定義為 **STABLE identifiers**：不能重編號、不能合併、也不能發明 `No.17+`。而且當使用者描述 bug 時，第一步應該先把問題映射到 1–3 個候選 Problem Map number，再帶到對應文件。文件也明講，如果內容被壓縮，至少仍要保留 16-row table 本體或清楚連結到它。[^1]

這代表如果你做的 `problemmap` skill 只有 Atlas family、沒有 `No.1–16` 這一層，那就已經失去 ProblemMap 原始功能的一部分。因為 ProblemMap 1.0 本身就是對外穩定故障語彙；例如 No.7 是「memory breaks across sessions」、No.13 是「multi-agent chaos」、No.14 是「bootstrap ordering」。[^14]

### 1.2 Problem Map 3.0 Atlas 是 route-first 診斷層，不是單純 FAQ

Atlas zh-tw 主頁把自己定位成產品入口，但同時也明說這一頁不是完整 freeze 文件、不是完整 casebook、不是完整 adapter 規格；真正要給 AI-facing 系統使用的 operational layer 在 Atlas/Adapter/Router 這一支。它也明確要求保留 `family / node / subtree / overlay / casebook / adapter / patch layer` 的區分。[^2]

`Atlas-to-AI Adapter v1` 進一步把這件事 formalize：它就是「官方 AI-facing routing and diagnosis layer」，而且文件直接寫明，這份 adapter 是用來把 atlas logic 壓縮進 prompts、TXT packs、routing flows、AI-facing debugging systems。這其實已經是「skill 化」最接近的官方藍圖。[^3]

### 1.3 Casebook、Runtime Modes、Failure Discipline 都是功能，不是附件

ProblemMap 3.0 的 Casebook 不只是範例集，它被定義為「teaching and exemplar companion」，負責教人和 AI 系統如何切 family anchor、boundary cases，以及 diagnosis 如何改變 first repair move。這代表 skill 若完全沒有 exemplar / boundary teaching 能力，教學模式與疑難邊界判讀會退化。[^15]

同樣地，Runtime Modes 文件清楚說：Atlas adapter 有四個正式 mode —— `Strict Routing`, `Teaching`, `Repair-First Preview`, `Compact Routing`；這四個 mode 是同一套 routing grammar 的不同受控視角，而不是可以悄悄合併成單一 generic behavior profile。[^5]

Failure Discipline 文件則定義了 skill 不應犯的錯：不能亂配 primary family、不能把 `why_primary_not_secondary` 弄弱、不能讓 broken invariant 消失、不能用高 confidence 掩蓋弱證據、不能太早給 repair 建議，也不能在 compact mode 偷掉必要欄位。[^6]

### 1.4 GlobalFixMap 是下游修復路由層，不應被塞回核心 skill 主上下文

GlobalFixMap README 說得很直接：它是一個結構化修復中心，裡面已經分成 LLM Providers、Agents & Orchestration、Retrieval、Embeddings、Chunking、Eval、Governance 等 family；對 LLM 的路由規則甚至寫成「先問是不是 tool/vendor-specific；如果是，就只選一個 family README 和一個 page，回 family + page + minimal fix + link」。[^4]

這代表 ProblemMap skill 的責任應該是 **diagnose + route**，而不是把 300+ 頁 fix docs 全灌進 SKILL.md。否則不只 context 爆炸，也會違反 ProblemMap 本身把 diagnosis 與 vendor/tool-specific fix 層分離的設計。[^4][^16]

## Component 2: 把 ProblemMap 做成 skill 時，哪些東西一定要保留

### 2.1 必保留的語義與欄位

若 `problemmap` skill 想保真，至少要保留以下 invariant：

1. `Problem Map 1.0` 的穩定編號與 symptom → number → file path 映射。[^1]
2. `Atlas` 的 route-first 順序：先 route，再 explain cut，再 repair preview。[^5][^6][^11]
3. `broken_invariant` 必須可見，不能只剩 topic-level 標籤。[^3][^5][^6]
4. `why_primary_not_secondary` 不能被 mode 壓扁到消失。[^5][^6][^11]
5. `confidence` 與 `evidence_sufficiency` 必須保留 honest discipline。[^3][^5][^6][^11]
6. `repair` 只能是 first move / first preview，不是 full repair closure。[^3][^5][^6][^11]
7. exemplar / casebook 只能輔助 routing，不能取代 structural rules。[^3][^15]

### 2.2 推薦採用 dual-lens output，而不是只保留單一版本

我建議 skill 的標準輸出改成雙層：

```json
{
  "diagnostic_mode": "strict",
  "pm1_candidates": [
    {"number": 7, "label": "memory breaks across sessions", "confidence": "medium"}
  ],
  "atlas": {
    "primary_family": "F?",
    "secondary_family": "F? | none",
    "why_primary_not_secondary": "...",
    "broken_invariant": "...",
    "best_current_fit": "family-level | node-level | unresolved_subtype | no-fit",
    "fit_level": "...",
    "fix_surface_direction": "...",
    "misrepair_risk": "...",
    "confidence": "high | medium | low",
    "evidence_sufficiency": "sufficient | partial | weak"
  },
  "global_fix_route": {
    "family": "optional",
    "page": "optional",
    "minimal_fix": "optional"
  }
}
```

這個設計的理由是：ProblemMap 1.0 提供穩定公共詞彙，Atlas Adapter 提供更細的 route-first 診斷欄位，而 GlobalFixMap 則負責 vendor/tool page routing。把三者分開輸出，才能保留原始系統的分層。[^1][^3][^4][^7]

## Component 3: `problemmap` skill 的推薦封裝方式

### 3.1 不要把全部文件塞進 SKILL.md；用 progressive disclosure

Skill Creator 的規範非常適合 ProblemMap：SKILL.md 應該保持 lean，只放 metadata、核心 workflow、模式選擇與 reference 導航；詳細內容放 `references/`，重複又需要穩定的處理放 `scripts/`。大檔應該 one-level linked，而不是讓 SKILL.md 自己變成數萬字百科。[^17]

對 ProblemMap 這種本身已經很大、而且明顯分層的體系，最安全的 skill 結構會像這樣：

```text
problemmap/
├── SKILL.md
├── references/
│   ├── pm1-taxonomy.md
│   ├── atlas-adapter-core.md
│   ├── atlas-runtime-modes.md
│   ├── atlas-failure-discipline.md
│   ├── canonical-casebook.md
│   ├── router-v1.txt
│   └── global-fix-routing.md
└── scripts/
    ├── extract_failure_case.py
    ├── diagnose_session.py
    └── emit_problemmap_event.py
```

### 3.2 每個 reference 對應原始功能，不要任意合併

| Skill 內部資源 | 對應原始來源 | 保留的原始功能 |
|---|---|---|
| `references/pm1-taxonomy.md` | `ProblemMap/README.md` | 16 個穩定編號與 symptom → file path contract[^1] |
| `references/atlas-adapter-core.md` | `Atlas/atlas-to-ai-adapter-v1.md` | adapter contract、routing stack、minimum schema[^3][^7] |
| `references/atlas-runtime-modes.md` | `Atlas/adapter-runtime-modes-v1.md` | strict/teaching/repair-preview/compact mode policy[^5] |
| `references/atlas-failure-discipline.md` | `Atlas/adapter-failure-discipline-v1.md` | 防漂移、防亂修、防過度自信[^6] |
| `references/canonical-casebook.md` | `Atlas/canonical-casebook-v1.md` | boundary cases 與 diagnosis-to-repair teaching[^15] |
| `references/router-v1.txt` | `Atlas/troubleshooting-atlas-router-v1.txt` | compact operational contract[^11] |
| `references/global-fix-routing.md` | `GlobalFixMap/README.md` | vendor/tool-specific family + page routing[^4] |

### 3.3 預設 mode 應該是 `Strict Routing`，不是 `Repair-First Preview`

Runtime Modes 文件明確指出 `Strict Routing Mode` 是 **default recommended adapter mode**；它最適合 issue triage、workflow incident routing、batch sorting、model-side routing control，也是最能代表整體 routing backbone 的 mode。[^5]

`Repair-First Preview Mode` 雖然很有產品感，但官方把它定位在 demos、support previews、route-and-suggest workflows；其主要風險是 overpromising，把 first move 說得像 full repair path。[^5][^6]

所以，`problemmap` skill 最合理的默認行為是：

- 預設 `strict`
- 使用者要求「教我為什麼」時切到 `teaching`
- 使用者明確要「先試什麼」時切到 `repair_preview`
- 批量或小模型時切到 `compact`

### 3.4 Skill 內應預留 `evolve` managed knowledge 區塊

`self_evolve_cycle.py` 不是把經驗寫到任意段落；它有固定的 skill-managed section title 與 markers：

- `## 自主維護知識（agent-managed）`
- `<!-- self-evolve-managed-knowledge:start -->`
- `<!-- self-evolve-managed-knowledge:end -->`

而 `_integrate_rules_into_skill_file()` 會在這個區塊內插入 `- [event_type] ...` 形式的知識列。若 skill 檔不存在，它甚至會先自動生成一個最小 `SKILL.md`。[^13]

因此，如果你要讓 `problemmap` skill 與 `evolve` 無痛整合，最好一開始就把這個 managed 區塊留在 SKILL.md 裡，而不是等日後讓 `evolve` 幫你硬插。[^13]

## Component 4: `evolve` 今天實際做了什麼

### 4.1 `evolve` skill 本身是對 `self_evolve_cycle.py` 的包裝

本地 `evolve` skill 定義（我在 `.copilot/skills/evolve/SKILL.md` 與 `.codex/skills/evolve/SKILL.md` 都看到了相同版本）指出，它的目標是執行完整 self-maintenance cycle，底層命令就是呼叫 `/home/paul_chen/.agents/tools/codex-insights/scripts/self_evolve_cycle.py`，並指定 `repo-root=/home/paul_chen`、`agents-root=/home/paul_chen/.agents`、`sessions-root=/home/paul_chen/.codex/sessions`。[^8]

這表示 `evolve` 並不是單純更新 AGENTS 的 prompt 小工具，而是一個會讀 sessions、產 insights、出決策報告、回寫 AGENTS / skill managed 區塊的 orchestration layer。[^8][^12]

### 4.2 它目前主要理解的是 generic event，不是 ProblemMap semantic diagnosis

`self_evolve_cycle.py` 的 `GLOBAL_EVENT_DEFAULTS` 目前包含的事件像是 `turn_aborted`、`context_compacted`、`wrong_approach`、`misunderstood_request`、`buggy_code`、`excessive_changes`。[^9]

`lesson_report.py` 也很保守：它只是掃最新 session JSONL，統計 `event_msg` 與 `response_item`，再根據 `turn_aborted` / `context_compacted` 給出非常通用的 patch proposal。它並不會判斷「這是 memory drift、hallucination、bootstrap ordering 還是 multi-agent chaos」。[^10]

`project_insights.py` 雖然會對所有 event type 做 time-weighted scoring，但它的 severity defaults 同樣是 generic，整體 scoring 也是基於事件頻率、時間權重與 severity，不是基於 ProblemMap 的語義層。[^11]

### 4.3 好消息是：它已經有 skill routing / skill writeback 能力

`self_evolve_cycle.py` 會讀 `.agents/routing/session-topic-routing.json` 作為 routing config；如果某個 `event_type` 落在 `topic_overrides`，就可以被路由到某個 skill。若沒有 override，non-global event 預設會變成一個以 `event_type` 正規化後命名的 skill。[^12]

之後，accepted rules 會被分流到 `AGENTS.md` 或 `skills/custom/<skill_id>/SKILL.md`；而 `_integrate_rules_into_skills()` 會直接更新該 skill 的 managed knowledge 區塊。甚至 skill cards、skill links、multi-agent skill pipeline 也都已經內建。[^12][^13]

這代表 `evolve` 缺的不是 writeback 機制，而是前面那一層「把失敗 session 轉成高品質 ProblemMap event / experience」的 semantic bridge。[^12][^13]

## Component 5: 最推薦的整合架構

### 5.1 不建議把 ProblemMap 直接 hard-merge 進 `evolve`

我不建議做「單顆超級 skill = ProblemMap + evolve」：

1. ProblemMap 本身是多層診斷 grammar；`evolve` 是學習與回寫 orchestrator。兩者職責不同。[^3][^8]
2. ProblemMap 有 explicit runtime modes、casebook、failure discipline；如果合併成單顆 skill，很容易把 mode selection 與 exemplar policy 混成一坨。[^5][^6][^15]
3. Skill Creator 規範強調 SKILL.md 應 lean、references one-level linked；ProblemMap 這種大型知識體更應拆分，不適合塞進單一巨型 body。[^17]

**最好的邊界是：ProblemMap 做診斷 skill，`evolve` 做經驗沉澱與規則整合。**[^3][^8][^17]

### 5.2 最小可行整合：做一個 `problemmap` custom skill + session bridge

我建議的 MVP 是：

1. 在 `.agents/skills/custom/problemmap/SKILL.md` 建立 canonical skill。[^13]
2. 增加 `scripts/extract_failure_case.py`：從 `.jsonl` session、tool outputs、error trace、最後幾個 user complaint turn 中，抽出「failure-bearing input」。這完全符合 Adapter 對最小輸入的期待：issue report、failing output、workflow collapse description、structured failure note。[^3][^17]
3. 讓 `problemmap` skill 以 `Strict Routing` 為預設 mode 跑 dual-lens diagnosis。[^5][^7]
4. 若診斷 `confidence` 太低或 `evidence_sufficiency=weak`，只輸出 unresolved diagnosis，不進入 experience writeback。[^6][^7][^11]
5. 若診斷夠穩，執行 `emit_problemmap_event.py`，產生 `event_type + decision_reason + evidence pointer` artifact，再交給 `evolve`。[^11][^12][^13]

### 5.3 Event 命名與 routing 要刻意設計，否則會長出一堆零散 skill

`_resolve_event_target()` 顯示 `self_evolve_cycle.py` 的 `topic_overrides` 是**精確 key-value 對應**，沒有 prefix/wildcard 邏輯。預設情況下，任何 non-global `event_type` 都會被轉成 skill id。[^12]

這意味著如果你直接輸出 `pm1-07-memory-breaks`、`pm1-13-multi-agent-chaos`、`atlas-f5-coherence-visibility` 等事件，而沒有 routing override，`evolve` 會傾向為每個 event type 建不同 skill。這不是你要的。[^12]

所以 MVP 有兩個安全做法：

- **做法 A：** 只輸出單一 `event_type=problemmap`，把細分類資訊放進 `decision_reason` / artifact 裡。
- **做法 B（我更推薦）：** 使用一組受控 event type（例如 `problemmap-pm1-07`, `problemmap-atlas-f5`），並在 `.agents/routing/session-topic-routing.json` 裡逐條 `topic_overrides` 到 `skill:problemmap`。[^12][^13]

做法 B 的好處是：你保留語義粒度，但回寫目標仍然集中在同一個 skill。缺點只是初始 mapping 要多寫一點。[^12]

### 5.4 `experience` 不應直接等於「一次模型想法」，而應是有門檻的 diagnosis card

如果目標是把 session failure 轉成 experience，我建議定義一個 `ProblemMap Experience Card`，至少包含：

```json
{
  "session_path": "...jsonl",
  "diagnostic_mode": "strict",
  "pm1_candidates": [...],
  "atlas": {...},
  "global_fix_route": {...},
  "event_type": "problemmap-pm1-07",
  "decision_reason": "broken_invariant=...; why_primary_not_secondary=...; misrepair=...",
  "writeback_gate": {
    "allow": true,
    "confidence": "medium",
    "evidence_sufficiency": "sufficient"
  }
}
```

這樣的 artifact 比單純說「這次 session 失敗了」有價值得多，因為它同時保留 ProblemMap 語義、Atlas route-first 解釋、修復方向與能否回寫的 gate。這個 gate 也符合 Atlas 對 confidence / evidence discipline 的要求。[^6][^7][^11]

## Component 6: 與 `evolve` 串起來後要怎麼用

### 6.1 何時觸發 ProblemMap skill

不需要在**所有** session 開始前都載入 ProblemMap。比較合理的是：

- 手動 postmortem：某個 session 明顯失敗後再跑。[^3][^11]
- 半自動觸發：當 session 中出現 `wrong_approach`、`misunderstood_request`、`buggy_code`、`excessive_changes`、`turn_aborted`、`context_compacted` 等 generic signals 時，才進入 ProblemMap 診斷。[^9][^10][^11]
- 批量回顧：針對最近一週 / 一批 session 跑 `problemmap` + `evolve`。[^8][^11][^13]

### 6.2 正常操作流程

我建議的日常使用流程是：

1. **正常工作 session**：不預載 ProblemMap。只有在錯誤/疑似錯誤 session 才進入下一步。[^9][^10]
2. **抽出 failure-bearing case**：用腳本從 JSONL 與 tool outputs 中萃取 case。[^3][^17]
3. **跑 `problemmap` skill（default strict）**：產出 dual-lens diagnosis。[^5][^7]
4. **若需要 human explanation**：再切 `teaching` mode。[^5]
5. **若需要 first move**：再切 `repair_preview` mode。[^5][^6]
6. **若 diagnosis 過 gate**：寫出 `ProblemMap Experience Card`，交給 `evolve`。[^6][^11][^13]
7. **執行 `evolve`**：讓它透過 insights / decision / integration 把重複問題沉澱成 managed knowledge。[^8][^13]

### 6.3 這樣整合後的價值

整合前，`evolve` 看到的是「generic 失敗事件」；整合後，它看到的是「被 ProblemMap 語義壓縮後的結構化經驗」。這會直接提升兩件事：

- 經驗的可重用性：從「這次 turn_aborted 很煩」變成「這類 session 常是 PM1-No.7 memory breaks across sessions / Atlas F? 類問題」。[^1][^14]
- 規則品質：因為寫回的不是純頻率訊號，而是經過 route-first、broken invariant、confidence gate 的診斷結果。[^6][^7][^11][^13]

## Recommended Implementation Path

### Phase 1 — 建 skill，不碰 `evolve` 核心

1. 在 `.agents/skills/custom/problemmap/` 建 skill skeleton，SKILL.md 內保留 managed knowledge markers。[^13]
2. 依照 Skill Creator 規範，把大文檔放 `references/`、把 session extractor / bridge 放 `scripts/`。[^17]
3. 將預設 mode 設為 `Strict Routing`，並明確提供 `teaching` / `repair_preview` / `compact` 開關。[^5]
4. 先做 dual-lens output，不要急著自動學習。[^1][^3][^7]

### Phase 2 — 加上 ProblemMap → experience bridge

1. 寫 `extract_failure_case.py` 讀 session JSONL 與關鍵 tool output。[^3][^10][^17]
2. 寫 `emit_problemmap_event.py` 產出 `event_type`、`decision_reason`、artifact path。[^12][^13]
3. 先用單一 `problemmap` event 或小量 exact `topic_overrides` 驗證 routing。[^12]
4. 只允許 `confidence >= medium` 且 `evidence_sufficiency != weak` 的 diagnosis 進 writeback。[^6][^7]

### Phase 3 — 讓 `evolve` 真正吃到 ProblemMap 經驗

1. 在 `.agents/routing/session-topic-routing.json` 加入 ProblemMap event → `skill:problemmap` 的 mapping。[^12]
2. 保持 `evolve` 原本的 ACP decision，讓它決定哪些 diagnosis 值得回寫。[^8][^13]
3. 觀察 `integration_report` 與 `problemmap/SKILL.md` 的 managed block 是否只累積高質量條目。[^8][^13]

### Phase 4 — 再考慮 deeper integration（選配）

若 MVP 穩定，下一步才值得改 `evolve` 內核：

- 擴充 `lesson_report.py`，加入 `problemmap_diagnoses` 區塊，而不只看 friction。[^10]
- 擴充 `project_insights.py` 的 severity config，讓 ProblemMap event type 有更合理的 scoring。[^11]
- 若 exact `topic_overrides` 太難維護，再考慮在 `self_evolve_cycle.py` 加 prefix / wildcard routing。[^12]

## Key Code Sources Summary

| Source | Purpose | Key Files |
|---|---|---|
| [onestardao/WFGY](https://github.com/onestardao/WFGY) | ProblemMap 原始診斷語法、Atlas、Router、Casebook、GlobalFixMap | `ProblemMap/README.md`, `ProblemMap/Atlas/atlas-to-ai-adapter-v1.md`, `ProblemMap/Atlas/adapter-runtime-modes-v1.md`, `ProblemMap/Atlas/adapter-failure-discipline-v1.md`, `ProblemMap/Atlas/canonical-casebook-v1.md`, `ProblemMap/Atlas/troubleshooting-atlas-router-v1.txt`, `ProblemMap/GlobalFixMap/README.md`[^1][^3][^4][^5][^6][^15] |
| Local `evolve` skill | self-maintenance entrypoint 與執行契約 | `/home/paul_chen/.copilot/skills/evolve/SKILL.md`, `/home/paul_chen/.codex/skills/evolve/SKILL.md`[^8] |
| Local evolve engine | session insights、lesson、routing、skill writeback | `/home/paul_chen/.agents/tools/codex-insights/scripts/self_evolve_cycle.py`, `lesson_report.py`, `project_insights.py`[^9][^10][^11][^12][^13] |
| Local skill framework docs | 如何把大型知識體拆成可用 skill | `/home/paul_chen/.codex/skills/skills/skill-creator/SKILL.md`[^17] |

## Bottom Line

如果你的目標是「不失去 ProblemMap 原本功能」，答案不是把 `troubleshooting-atlas-router-v1.txt` 直接當唯一 skill 本體，也不是把 ProblemMap 整包合併到 `evolve`。最穩的落地方案是：

- **做一個獨立 `problemmap` skill**
- **預設 `Strict Routing`**
- **輸出 dual-lens diagnosis（PM1 stable numbers + Atlas route-first fields）**
- **把 GlobalFixMap 當下游 fix router，不塞進主 prompt**
- **讓 `evolve` 只吃經過 confidence/evidence gate 的 ProblemMap experience artifacts**[^1][^3][^4][^5][^6][^7][^11][^12][^13]

這樣你得到的是一個可單獨使用的診斷 skill，同時也得到一條能把失敗 session 穩定轉成 reusable experience 的學習鏈。[^8][^13]

## Confidence Assessment

高信心部分：我可以確定 ProblemMap 至少有四個對 skill 設計至關重要的層 —— PM1 穩定編號語彙、Atlas Adapter/Router、Casebook exemplar layer、GlobalFixMap downstream repair routing —— 且這些層在官方文件中被明確區分；同時，我也可以確定 `evolve` 目前具備 session 掃描、decision、skill routing、skill-managed writeback 的現成能力。[^1][^3][^4][^8][^12][^13][^15]

中高信心部分：我判斷 **獨立 ProblemMap skill + evolve bridge** 優於 hard-merge，這是基於官方文件對 mode / failure discipline / progressive disclosure 的要求，以及 `self_evolve_cycle.py` 的現有接口設計；這部分屬於有根據的架構建議，而不是 repo 已經內建的成品。[^5][^6][^12][^17]

中等信心部分：`problemmap` skill 最終應該放在 `.copilot/skills/`、`.codex/skills/` 還是 `.agents/skills/custom/` 當 canonical source，需要你之後在實際 skill runtime 中做一次路徑決策。我的判斷依據是：本地 `evolve` skill 定義存在於 `.copilot` 與 `.codex`，而 `self_evolve_cycle.py` 寫回路徑則是 `.agents/skills/custom/<skill>/SKILL.md`；因此我把「規範 canonical source 或做同步腳本」列為實作注意事項。[^8][^13]

## Footnotes

[^1]: `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/README.md:1-20` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/README.md:481-500` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^2]: `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md:56-83` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md:36-45` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^3]: `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/atlas-to-ai-adapter-v1.md:1-60` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/atlas-to-ai-adapter-v1.md:188-280` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/atlas-to-ai-adapter-v1.md:478-543` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^4]: `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/GlobalFixMap/README.md:1-22` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/GlobalFixMap/README.md:125-177` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/GlobalFixMap/README.md:195-217` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^5]: `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/adapter-runtime-modes-v1.md:97-116` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/adapter-runtime-modes-v1.md:138-242` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/adapter-runtime-modes-v1.md:348-444` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/adapter-runtime-modes-v1.md:591-653` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^6]: `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/adapter-failure-discipline-v1.md:96-170` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/adapter-failure-discipline-v1.md:423-490` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^7]: `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/troubleshooting-atlas-router-v1.txt:13-90` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^8]: `/home/paul_chen/.copilot/skills/evolve/SKILL.md:1-58`; `/home/paul_chen/.codex/skills/evolve/SKILL.md:1-58`.
[^9]: `/home/paul_chen/.agents/tools/codex-insights/scripts/self_evolve_cycle.py:21-45`.
[^10]: `/home/paul_chen/.agents/tools/codex-insights/scripts/lesson_report.py:14-68`; `/home/paul_chen/.agents/tools/codex-insights/scripts/lesson_report.py:71-98`.
[^11]: `/home/paul_chen/.agents/tools/codex-insights/scripts/project_insights.py:16-24`; `/home/paul_chen/.agents/tools/codex-insights/scripts/project_insights.py:70-147`; `/home/paul_chen/.agents/tools/codex-insights/scripts/project_insights.py:151-184`.
[^12]: `/home/paul_chen/.agents/tools/codex-insights/scripts/self_evolve_cycle.py:952-1073`; `/home/paul_chen/.agents/tools/codex-insights/scripts/self_evolve_cycle.py:2268-2589`.
[^13]: `/home/paul_chen/.agents/tools/codex-insights/scripts/self_evolve_cycle.py:1674-1810`; `/home/paul_chen/.agents/tools/codex-insights/scripts/self_evolve_cycle.py:1824-1845`; `/home/paul_chen/.agents/tools/codex-insights/scripts/self_evolve_cycle.py:2587-2697`.
[^14]: `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/README.md:652-667` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^15]: `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/canonical-casebook-v1.md:1-35` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/canonical-casebook-v1.md:47-60` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/Atlas/canonical-casebook-v1.md:64-120` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^16]: `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/README.md:42-56` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`); `/home/paul_chen/prj_pri/problemmap/WFGY/ProblemMap/GlobalFixMap/README.md:160-177` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^17]: `/home/paul_chen/.codex/skills/skills/skill-creator/SKILL.md:11-24`; `/home/paul_chen/.codex/skills/skills/skill-creator/SKILL.md:47-91`; `/home/paul_chen/.codex/skills/skills/skill-creator/SKILL.md:114-124`.
