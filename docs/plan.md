# Research plan

## Problem
目前進入 `problemmap` skill 的設計規劃階段。使用者已要求：在這份計畫確認後，開始起草 `problemmap` skill 的 skeleton 檔案結構，並把本次討論過的詳細計畫同步落到專案內的 `docs/plan.md` 與 `docs/todo.md`。這一輪要把四件事講清楚：

1. `SKILL.md` 除了先前討論的 mode / output contract / evolve bridge 外，還必須把 **upstream ProblemMap GitHub repo** 納入 reference system。
2. 當 skill 本地找不到需要的 ProblemMap 原文、或本地 reference 不完整時，應可**自主從 GitHub clone `https://github.com/onestardao/WFGY`**，再從其中的 `ProblemMap/` 路徑取得 canonical source。
3. 要先定義好 `references/` 的結構、如何落地，以及 `scripts/` 各檔案的責任邊界，之後才能安全地開始搭 skill skeleton。
4. 要明確列出下一步實作會建立哪些檔案、放在哪裡，以及哪些只是 stub / placeholder、哪些會先寫成可讀文檔。

## Approach
1. 保持 `SKILL.md` 精簡，只放：觸發條件、輸入來源、mode 切換、dual-lens 輸出契約、reference loading order、GitHub fallback policy、`evolve` managed knowledge 區塊。
2. 把 `references/` 設計成 **two-tier reference system**：
   - 第一層：隨 skill 一起存在的 curated local references，放高頻、結構化、可直接引用的 extracts。
   - 第二層：runtime-populated upstream clone，當第一層沒有足夠資料時，再自動 clone / update upstream `WFGY` repo 取回 canonical source。
3. 為 upstream source 補一個明確 policy：
   - 預設優先使用本地 curated references。
   - 找不到時，執行 `ensure_upstream_problemmap` 類腳本，將 upstream clone 到固定路徑後再解析。
   - clone 完成後只讀 `ProblemMap/` 所需子樹，不把整個上游 repo 內容直接塞進 `SKILL.md`。
4. 調整原本的 `scripts/` 規劃：除了 `extract_failure_case.py`、`diagnose_session.py`、`emit_problemmap_event.py`，還需要一支專門處理 upstream source acquisition / refresh 的腳本。
5. 本輪把計畫更新到可直接施工的程度；待使用者核准後，下一步就實際建立 docs 與 skill skeleton。

## Todos
- 定義 GitHub-backed reference sourcing 與 clone fallback 規則
- 定義 `references/` 目錄結構、每一份 reference 的用途與落地方式
- 定義 `scripts/` 目錄結構與各腳本責任
- 準備下一步的 skeleton implementation plan

## Notes
- 建議把 runtime clone 放在 `problemmap/references/upstream/WFGY/` 或等價的 skill-local cache 路徑，視為 reference cache，而不是 commit 進版控的正式內容。
- 建議在 `references/` 內補一份 machine-readable source manifest（例如 `upstream-source.json`），記錄 repo URL、ref/branch、sparse paths、clone target 與 required files，讓 script 可 deterministic 地補齊來源。
- 建議 reference loading order 固定為：`curated local references -> existing upstream clone -> clone/update upstream -> fail loudly`。
- `references/` 應保留 normalized extracts、source map 與 upstream policy，不應把完整 upstream repo 當成平時熱路徑上下文。
- 這一輪是規劃與討論，不建立實際 skill 檔案。

## References layout proposal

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
│   ├── global-fix-routing.md
│   ├── upstream-source.json
│   └── upstream/
│       └── WFGY/        # runtime clone cache, not committed
└── scripts/
    ├── ensure_upstream_problemmap.py
    ├── extract_failure_case.py
    ├── diagnose_session.py
    └── emit_problemmap_event.py
```

- `references/*.md`：放會被高頻讀取的 normalized extracts，內容應對應官方原始文件分層，而不是任意揉成一份超長摘要。
- `references/upstream-source.json`：機器可讀的 source manifest，至少記錄 upstream repo URL、預設 branch/ref、需要的 sparse-checkout 路徑、clone 目標位置、required files。
- `references/upstream/WFGY/`：只在需要時由 script 補齊的 runtime clone cache；用途是 fallback 到 canonical source，不作為日常熱路徑的主要上下文。
- 落地方式建議為：先人工整理第一批 curated references，再讓 `ensure_upstream_problemmap.py` 按 manifest 補齊上游來源，之後 `diagnose_session.py` 才統一走 reference loader。

## Scripts design

### 1. `ensure_upstream_problemmap.py`

- 作用：確保 upstream `WFGY/ProblemMap` 可以在本地被 deterministic 地取得，作為 reference fallback。
- v1 演算法：**manifest-driven deterministic clone/update**
  1. 讀取 `references/upstream-source.json`
  2. 檢查 `required_files` 是否已存在於本地 clone target
  3. 若不存在：執行 clone（可用 sparse-checkout，只抓必要子樹）
  4. 若已存在但 ref 不符或檔案缺漏：執行 fetch/update
  5. 再次驗證 `required_files`
  6. 回傳本地可讀的 canonical paths；若仍缺失則明確失敗
- 設計原則：idempotent、可重跑、明確報錯，不做靜默 fallback。

### 2. `extract_failure_case.py`

- 作用：把 session `.jsonl`、tool outputs、error trace、使用者 complaint turn 萃取成一個適合送進 ProblemMap 的 `failure-bearing case`。
- v1 演算法：**rule-based event window extraction**
  1. 依時間順序解析 session records
  2. 尋找 failure anchors：例如 `turn_aborted`、`context_compacted`、命令 exit code 非 0、顯式 error keyword、使用者指出「不對／壞了／失敗」的 turn
  3. 以 anchor 為中心，往前後收斂出最小必要窗口
  4. 正規化為 `expected / actual / evidence / recent actions / candidate failure signals`
  5. 輸出結構化 case JSON
- 設計原則：先用可審計的規則法，不在 v1 導入 embeddings 或學習式分類器。

### 3. `diagnose_session.py`

- 作用：協調 reference loading、mode 選擇、診斷 prompt 組裝、schema 驗證，產出 dual-lens diagnosis。
- v1 演算法：**rule-guided retrieval + prompt-constrained routing**
  1. 載入 curated references
  2. 若缺 reference，呼叫 `ensure_upstream_problemmap.py`
  3. 根據 case signal 做第一輪 reference selection（PM1 / Atlas / Casebook / GlobalFixMap）
  4. 依 mode 組 diagnosis prompt，要求輸出固定 schema
  5. 驗證輸出是否包含 `pm1_candidates`、`primary_family`、`why_primary_not_secondary`、`broken_invariant`、`confidence`、`evidence_sufficiency`
  6. 若 schema 不完整或 evidence 太弱，回 unresolved diagnosis
- 設計原則：讓 LLM 負責 route-first 診斷，但由腳本負責資料準備、reference 選取與 output gating。

### 4. `emit_problemmap_event.py`

- 作用：把 diagnosis 轉成 `evolve` 可消化的 experience artifact / event。
- v1 演算法：**gated event emission**
  1. 讀取 diagnosis JSON
  2. 檢查 gate：例如 `confidence >= medium` 且 `evidence_sufficiency != weak`
  3. 依 `pm1_candidates` 與 `primary_family` 轉成受控 `event_type`
  4. 生成 `decision_reason`、evidence pointer、artifact JSON
  5. 輸出給 `evolve` 或 routing config 使用
- 設計原則：只把夠穩的 diagnosis 轉成經驗，避免把模糊判斷污染 managed knowledge。

## Landing phases

### Phase 0 — Source bootstrap
- 先確立 `references/upstream-source.json` 的 schema 與 clone target。
- 決定是否用 sparse-checkout，只取 `ProblemMap/` 與必要根層檔案。
- 完成後，reference loader 才有穩定 source-of-truth。

### Phase 1 — Curated references MVP
- 手工建立第一批 local curated references：PM1 taxonomy、Atlas adapter core、runtime modes、failure discipline、router、global fix routing。
- 目標是讓常見診斷場景不必每次碰 upstream clone。

### Phase 2 — Failure case extraction
- 落地 `extract_failure_case.py`，先支援 session JSONL + shell/tool error。
- 輸出統一的 case JSON，成為後續 diagnosis 的唯一入口。

### Phase 3 — Diagnosis orchestration
- 落地 `diagnose_session.py`，打通 reference loader、mode selection、schema validation。
- 先支援 `strict`；`teaching` / `repair_preview` / `compact` 在後續疊加。

### Phase 4 — Experience bridge
- 落地 `emit_problemmap_event.py`，把 diagnosis 經 gate 後轉為 `evolve` artifact。
- 配合 `.agents/routing/session-topic-routing.json` 做單 skill 收斂。

### Phase 5 — Hardening
- 補 dedupe、update policy、refresh strategy、錯誤訊息品質。
- 若 exact overrides 太多，再考慮擴充 routing 能力，而不是在 v1 提早加複雜度。

## Requested implementation scope

### A. Project docs outputs
- 在 `/home/paul_chen/prj_pri/problemmap/docs/plan.md` 寫入本次 session plan 的詳細版，內容以「可供日後回看與接手」為目標，而不是只留摘要。
- 在 `/home/paul_chen/prj_pri/problemmap/docs/todo.md` 建立 implementation checklist，至少列出 docs、skill skeleton、references、scripts、後續 integration 的待辦。

### B. Skill skeleton target
- 以 `.agents/skills/custom/problemmap/` 作為 canonical skill target，理由是它與 `evolve` 的 managed writeback 路徑一致。
- 初版只建立 skeleton，不完成完整診斷邏輯。
- 預計建立：
  - `.agents/skills/custom/problemmap/SKILL.md`
  - `.agents/skills/custom/problemmap/references/`
  - `.agents/skills/custom/problemmap/references/upstream-source.json`
  - `.agents/skills/custom/problemmap/references/upstream/`
  - `.agents/skills/custom/problemmap/scripts/ensure_upstream_problemmap.py`
  - `.agents/skills/custom/problemmap/scripts/extract_failure_case.py`
  - `.agents/skills/custom/problemmap/scripts/diagnose_session.py`
  - `.agents/skills/custom/problemmap/scripts/emit_problemmap_event.py`

### C. What will be stubbed in the first implementation pass
- `SKILL.md`：先寫清楚觸發條件、mode、reference loading order、輸出契約、managed block，不先塞完整知識內文。
- `references/*.md`：先建立第一批 curated reference 檔與最小內容，保留對應官方文件來源。
- `upstream-source.json`：先寫可運作的 source manifest。
- `scripts/*.py`：先建立 CLI contract、輸入輸出 schema、主流程註解與 TODO，必要時只實作最小 happy-path。

### D. Execution order when implementation starts
1. 先寫 `docs/plan.md`
2. 再寫 `docs/todo.md`
3. 再 scaffold `.agents/skills/custom/problemmap/` 的目錄與檔案
4. 最後檢查 skeleton 是否與 `evolve` writeback 需求相容

## Progress
- 已完成研究與雙路徑輸出：
  - `/home/paul_chen/prj_pri/problemmap/research-p-map.md`
  - `/home/paul_chen/.copilot/session-state/4604c9c0-8e1b-41ea-a72d-537fda4708e6/research/https-github-com-onestardao-wfgy-blob-main-problem.md`
- 目前 follow-up 重點：澄清 `Troubleshooting Atlas Router v1` 可以作為 system prompt / 前置上下文使用，但應被視為 route-first 分析層，而不是完整自動修復引擎。
- 新的 follow-up：評估使用者可用的 `evolve` skill 是否適合與 ProblemMap/Router 整合，並比較「獨立 skill」與「直接合併」兩種方案。
- 已完成新的研究基礎蒐集：
  - 本地 clone：`/home/paul_chen/prj_pri/problemmap/WFGY`（commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`）
  - 已讀 ProblemMap 1.0 / Atlas Adapter / Runtime Modes / Failure Discipline / Casebook / GlobalFixMap
  - 已讀 `evolve` skill 定義與 `self_evolve_cycle.py`、`project_insights.py`、`lesson_report.py`
- 已完成第二份深度研究報告：
  - `/home/paul_chen/.copilot/session-state/4604c9c0-8e1b-41ea-a72d-537fda4708e6/research/problemmap-skill-problem-clone-https-github-com-on.md`
- 報告主結論：
  - 建議採用 **standalone `problemmap` skill + evolve bridge**
  - `problemmap` skill 預設 mode 應為 `Strict Routing`
  - skill 輸出應保留 `PM1 stable numbers + Atlas route-first schema` 的 dual-lens diagnosis
  - `GlobalFixMap` 應作為下游 fix router，不應整包塞入 skill 主 prompt
  - `evolve` 應只接收通過 confidence / evidence gate 的 ProblemMap experience artifact
- 目前規劃中的新增要求：
  - 把 upstream `WFGY/ProblemMap` 視為 skill reference system 的 canonical source
  - 本地 reference 不足時，skill 可以自主 clone upstream repo 來補 reference
  - `scripts/` 需新增 upstream source acquisition / refresh 腳本，而不只 session diagnosis 相關腳本
- 已完成專案內文件同步：
  - `/home/paul_chen/prj_pri/problemmap/docs/plan.md`
  - `/home/paul_chen/prj_pri/problemmap/docs/todo.md`
- 已完成 `problemmap` skill skeleton：
  - `/home/paul_chen/.agents/skills/custom/problemmap/SKILL.md`
  - `/home/paul_chen/.agents/skills/custom/problemmap/references/`
  - `/home/paul_chen/.agents/skills/custom/problemmap/references/upstream-source.json`
  - `/home/paul_chen/.agents/skills/custom/problemmap/scripts/ensure_upstream_problemmap.py`
  - `/home/paul_chen/.agents/skills/custom/problemmap/scripts/extract_failure_case.py`
  - `/home/paul_chen/.agents/skills/custom/problemmap/scripts/diagnose_session.py`
  - `/home/paul_chen/.agents/skills/custom/problemmap/scripts/emit_problemmap_event.py`
- 已完成初步驗證：
  - 4 支 Python scripts 已通過 `python -m py_compile`
  - 4 支 scripts 的 `--help` CLI 皆可正常執行
  - smoke test `extract -> diagnose -> emit` 已成功產出 `problemmap-pm1-07`
  - 驗證產生的 `__pycache__` 已清除
- 目前 skeleton 狀態：
  - `SKILL.md` 已具備 trigger、mode、reference loading order、dual-lens output contract、managed block
  - `references/` 已有第一批 curated stubs 與 upstream manifest
  - `diagnose_session.py` 目前仍是 heuristic skeleton，尚未升級為完整 Atlas route-first orchestration
  - upstream clone fallback 已具 manifest 與 script，但尚未在本次任務中實際執行 clone
- 已升級為可用的 development skill：
  - skill 部署位置：`/home/paul_chen/.agents/skills/custom/problemmap`
  - 新增 `references/atlas-family-core.md`，納入 Atlas 七大族系核心資訊
  - `ensure_upstream_problemmap.py` 已支援 local dev seed 與 GitHub fallback
  - `upstream-source.json` 已配置本機開發中 `WFGY` 路徑作為 seed candidate
  - `emit_problemmap_event.py` 已改為優先輸出 `problemmap-atlas-f*` 事件型別
- 已完成實際部署驗證：
  - `references/upstream/WFGY/` 已由 `/home/paul_chen/prj_pri/problemmap/WFGY` 以 `seed-copied` 方式建置
  - `diagnose_session.py --ensure-upstream` 已成功讀取本機 seed 後完成 smoke test
  - smoke test 目前可輸出 `F4 Execution & Contract Integrity` 與 `problemmap-atlas-f4`
