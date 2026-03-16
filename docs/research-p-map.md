# WFGY `ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md` 使用研究

## Executive Summary

`wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md` 是 Problem Map 3.0 的主產品入口頁；它負責告訴你 Atlas 是什麼、快速上手怎麼走，以及下一步該進哪個子文件，但它不是完整 freeze 文件、casebook、adapter 規格或 patch 歷史。[^1]

如果你想「今天就開始用」，官方最短路徑不是先把整套 Atlas 全讀完，而是先下載 `Troubleshooting Atlas Router v1` 的 TXT，貼進 ChatGPT、Claude、Gemini、Cursor、Copilot 或既有 AI workflow，再附上一個真實案例，讓模型依 Router 的 output contract 進行 route-first 判讀。[^2][^3][^4]

這套系統的重點不是替錯誤再取一個名字，而是更早切對 failure family、說清楚為什麼這個 family 是主切口、找出 broken invariant、選對 first fix direction，並把 `confidence` 與 `evidence_sufficiency` 保留下來。[^20][^6][^7]

當證據不夠時，正確做法是補 actual output、expected vs actual、logs、trace、schema 或 workflow context；當你需要更深的教學案例、完整 family 結構或 repair-facing material，再升級到 Atlas Hub、Fixes Hub、Casebook 或更深層 WFGY 文件。[^8][^9][^10][^15][^16]

## 核心文件角色對照

| 文件 | 角色 | 你什麼時候看 |
|---|---|---|
| `ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md` | 主產品入口、公開總覽 | 第一次接觸 Atlas，想先知道它是什麼、應該怎麼開始時[^1] |
| `ProblemMap/Atlas/troubleshooting-atlas-router-v1.txt` | 精簡 route-first TXT pack | 想立刻把真實 case 丟給模型做第一輪 routing 時[^14][^7] |
| `ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md` | 實際操作指南 | 想知道要貼什麼輸入、怎麼下 prompt、怎麼讀輸出時[^4][^5][^6] |
| `ProblemMap/Atlas/README.md` | Atlas Hub／控制室 | 想看 deeper docs、閱讀順序、Hub 與各子文件分工時[^10][^15] |
| `ProblemMap/Atlas/Fixes/README.md` | 修復層入口 | 已完成 routing，準備決定 first repair move 與是否升級 deeper exploration 時[^9] |

## Prerequisites

開始前最少需要三樣東西：一份 `Troubleshooting Atlas Router v1` TXT、你平常會用的模型／AI workflow，以及一個「真實案例」。官方 quick start 明確建議把 TXT 載入 ChatGPT、Claude、Gemini、Cursor、Copilot 或其他既有 workflow，而不是先學完整 Atlas。[^2][^4][^11]

所謂真實案例，可以是 bug 描述、issue 內容、錯誤摘要、workflow trace、expected vs actual、prompt/output 配對、JSON failure sample，或附上下文的短 log。官方也明講：你不需要完美 schema，但案例越具體、越有 artifact，routing 越準。[^12]

另外要先有心理準備：目前繁中只翻了這一頁，從這頁連出去的其他 Atlas 文件大多還是原文英文。[^13]

## Steps

### 1. 先把這個 zh-tw 檔當成「前門」

這份 zh-tw 文件自己的 AI note 就寫得很清楚：它是 Problem Map 3.0 的主要產品入口頁，適合先理解 Atlas 在產品層的定位；如果你只想走最短、最快能用的路，就先看 quick-start，想看更深結構再進 Atlas Hub。[^1]

### 2. 想最快上手，就直接拿 Router TXT

主頁的 `60 秒上手`、快速導航，以及 Atlas Hub 的 `New here? Start here first` 都把 `Troubleshooting Atlas Router v1 TXT Pack` 放在最前面的 beginner 路徑；Hub 甚至明說「先 load the TXT，先在實務中試，再回頭看 deeper system」。[^2][^3][^10]

### 3. 把 Router TXT 貼進模型上下文，再貼一個真實案例

Usage Guide 給的最短流程是：先貼 Router TXT，接著貼一個真實案例，然後要求模型「using the Router output contract」做 routing。最小 prompt 其實很短，重點不是寫長 prompt，而是讓模型遵守 Router contract。[^4][^5]

```text
Use the attached Troubleshooting Atlas Router v1.

Route the following case using the Router output contract.

Case:
[paste your bug, issue, trace, workflow failure, or structured-output failure here]
```
[^4]

### 4. 讓你的 case 至少有「預期 / 實際 / 證據」

官方說 Router 最吃香的輸入，是 `expected behavior`、`actual behavior`，再加上一個具體 artifact，例如 output、log、schema、snippet 或 trace。對不同 case 類型，重點會不同：RAG/grounding 看 user question、retrieved chunk、final answer；workflow/agent 看 task、step order、trace；structured output 看 schema、actual output、parse failure；safety/governance 看 visible vs inferred 與 boundary drift。[^12][^17]

### 5. 依固定欄位順序讀輸出，不要只看一句結論

Usage Guide 建議按固定順序讀：`primary_family`、`secondary_family`、`why_primary_not_secondary`、`broken_invariant`、`best_current_fit`、`first_fix_direction`、`misrepair_risk`、`confidence`、`evidence_sufficiency`。[^5]

其中最該盯的是三個地方：`why_primary_not_secondary` 代表切分是否有結構理由；`broken_invariant` 是 routing 連到 repair 的橋；`first_fix_direction` 只代表第一步，不是完整解法。Router TXT 也重申同樣的 discipline：`route first; repair second`、`secondary_family is not decoration`、`confidence must follow evidence`。[^6][^7]

### 6. `confidence` 低時，先補證據，不要先怪 Router

如果輸出顯示 `confidence` 低、`evidence_sufficiency` 低，甚至 `need_more_evidence=yes`，官方文件直接說這往往代表 Router 在誠實工作。下一步通常是補 actual output、expected vs actual、logs、trace、schema/container、workflow step order 或 evidence source。[^8]

### 7. 先做 first repair move，再決定要不要升級

Fixes Hub 把正常流程寫成：先 route case，判出 `primary family`、`secondary family`、`broken invariant`、`best current fit`；再用 official fix surface 決定第一修復方向與 misrepair；只有在需要更深探索時，才升級到 atlas-to-WFGY bridge、community pack 或更實驗性的 planning layer。[^9]

## 建議輸入模板

### 最小模板

```text
Use the attached Troubleshooting Atlas Router v1.

Route the following case using the Router output contract.

Case:
[貼上案例]
```
[^4]

### 比較穩的模板

```text
Use Troubleshooting Atlas Router v1.

Please do the following in order:
1. identify the most likely primary family
2. identify the strongest neighboring family only if it is real
3. explain why the primary cut is stronger
4. identify the broken invariant
5. identify the best current fit at the highest honest resolution
6. give the first repair direction
7. warn about the most likely misrepair
8. report confidence and evidence sufficiency honestly

Case:
[貼上案例]
```
[^5]

## 怎麼判讀幾個關鍵欄位

- `primary_family`：最可能的主要 failure region，也就是「最早的決定性故障」大概落在哪一區。[^6][^7]
- `secondary_family`：最強的鄰近壓力；如果沒有，好的答案可以是 `none`，不應為了看起來聰明硬塞一個 second label。[^6][^7][^19]
- `why_primary_not_secondary`：這是判斷 cut 有沒有站得住腳的關鍵欄位；如果它很弱，整體 route 通常也不穩。[^6]
- `broken_invariant`：告訴你壞掉的是哪種結構條件，它是 routing 接 repair 的橋。[^6]
- `best_current_fit`：案例目前支撐到的最高誠實解析度；如果證據薄，停在 family-level 往往比硬做 node-level 更正確。[^6][^7]
- `first_fix_direction`：只表示第一步，不是完整修復方案。[^6][^7]
- `misrepair_risk`：指出最容易做錯的第一步。[^6]
- `confidence` / `evidence_sufficiency`：前者應跟著證據走，後者則說明目前材料夠不夠支撐這個 cut。[^6][^7]

## 如果你要把它嵌進 AI workflow

Usage Guide 給的 safest first-version pattern 是：case 進入系統後，先由 Router 產生 route-first output，系統只讀 `primary_family`、`broken_invariant`、`first_fix_direction`、`confidence`；如果 `confidence` 夠高，再往 first repair workflow 前進；如果不夠，就要求更多證據或升級到 richer Atlas layer。[^18]

## 什麼時候要離開這一頁，往更深文件走

如果你只是第一次上手，Atlas Hub 的建議非常直接：先用 TXT 或 Usage Guide，其他 stack 之後再探索。[^10]

如果你要看整體產品定位，回主頁；如果你要看完整 Atlas 結構、閱讀順序與文件族譜，看 `ProblemMap/Atlas/README.md`；如果你要把 routing 接到 first repair move，看 `ProblemMap/Atlas/Fixes/README.md`；如果你需要更深 family structure、teaching cases、patch history 或 bridge logic，就回 full Atlas、Casebook、Adapter 文件。[^1][^9][^10][^15][^16]

我會把官方路徑簡化成下面這樣：

1. `zh-tw 主頁`：理解這套東西是什麼、值不值得用。[^1][^11]
2. `Router TXT + Usage Guide`：跑第一個真實 case。[^4][^10][^15]
3. `Fixes Hub`：把 route 轉成 first repair move。[^9]
4. `Atlas Hub / Full Atlas / Casebook / Adapter`：真的需要更深結構、教學案例或更嚴格 routing 時再進。[^10][^15][^16]

## 常見誤用

- 不要把 Router 當成完整 autonomous repair engine、benchmark framework、root-cause analysis suite，或 logs/traces 的替代品。[^16]
- 不要忽略 `confidence` 和 `evidence_sufficiency`；這兩個欄位本來就是讓你知道「現在能不能動手」用的。[^6][^7][^19]
- 不要在應該是 `none` 時硬塞 `secondary_family`，也不要把 `secondary_family` 當裝飾。[^6][^7][^19]
- 不要因為案例聽起來危險就全丟到 F6，也不要因為是 structured-output failure 就自動判成 F7；官方點名這些正是 Router 想減少的偏差。[^17][^19]
- 不要從 route 直接跳 full implementation；Fixes Hub 建議的乾淨流程是 `route -> first repair -> deeper exploration -> implementation`。[^9]

## 補充觀察

repo 根 README 的 `Want the fastest path` 區塊把 Usage Guide 寫成 `troubleshooting-atlas-router-v1-usage-guide.md`，但 zh-tw 主頁、Atlas Hub 與實際存在的操作指南文件都使用 `troubleshooting-atlas-router-v1-usage.md`。實際使用時，請以 `usage.md` 這個檔名為準。[^11][^3][^10][^4]

## Confidence Assessment

高信心部分：我可以確定這個 zh-tw 檔的角色是「產品入口頁」，而 repo 目前公開文件給出的最快使用方式就是 `Router TXT -> 真實案例 -> 依 output contract 路由 -> 先做 first repair move`；Hub、Usage Guide 和 Fixes Hub 的分工也相當清楚。[^1][^4][^7][^9][^10]

中等信心部分：我沒有在真人 LLM 介面裡實跑一個案例，所以我不對「實際模型效果有多好」做額外宣稱；我整理的是 repo 文件目前明確承諾的使用流程、輸入／輸出規格與升級路徑。[^4][^8][^16]

## Footnotes

[^1]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md#L56-L83), `ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md:56-83` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^2]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md#L106-L119), `ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md:106-119` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^3]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md#L123-L135), `ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md:123-135` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^4]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md#L71-L107), `ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md:71-107` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^5]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md#L241-L305), `ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md:241-305` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^6]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md#L335-L387), `ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md:335-387` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^7]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/troubleshooting-atlas-router-v1.txt#L13-L69), `ProblemMap/Atlas/troubleshooting-atlas-router-v1.txt:13-69` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^8]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md#L417-L440), `ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md:417-440` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^9]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/Fixes/README.md#L140-L152), `ProblemMap/Atlas/Fixes/README.md:140-152`; [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/Fixes/README.md#L374-L408), `ProblemMap/Atlas/Fixes/README.md:374-408` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^10]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/README.md#L50-L107), `ProblemMap/Atlas/README.md:50-107` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^11]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/README.md#L53-L59), `README.md:53-59`; [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/README.md#L97-L126), `README.md:97-126` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^12]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md#L211-L237), `ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md:211-237`; [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md#L311-L331), `ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md:311-331` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^13]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md#L88-L93), `ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md:88-93` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^14]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md#L336-L375), `ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md:336-375`; [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/README.md#L259-L268), `ProblemMap/Atlas/README.md:259-268` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^15]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/README.md#L489-L515), `ProblemMap/Atlas/README.md:489-515` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^16]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md#L184-L207), `ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md:184-207`; [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md#L557-L577), `ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md:557-577` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^17]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md#L444-L502), `ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md:444-502` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^18]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md#L581-L612), `ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md:581-612` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^19]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md#L616-L629), `ProblemMap/Atlas/troubleshooting-atlas-router-v1-usage.md:616-629` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
[^20]: [onestardao/WFGY](https://github.com/onestardao/WFGY/blob/29f969848110ce21c27eec3b0fa2ce36f8fc65f6/ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md#L216-L242), `ProblemMap/wfgy-ai-problem-map-troubleshooting-atlas.zh-tw.md:216-242` (commit `29f969848110ce21c27eec3b0fa2ce36f8fc65f6`).
