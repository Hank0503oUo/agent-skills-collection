---
name: lm-orchestrator
description: >
  拆解任務為 subtasks、決定何時查 RAG 或交給本地模型、用 Codex 做 code review、
  決定哪些 pattern 值得回灌 RAG。與 lm-studio-mcp + multi-ai-collab + codex plugin 搭配使用。
version: 1.2.0
category: orchestration
tags: [lm-studio, rag, code-generation, review, codex, subtasks, multi-agent]
---

# LM Orchestrator

與 `lm-studio-mcp` MCP server、`multi-ai-collab` MCP server 及 `codex plugin` 搭配，完成：
**任務拆解 → 本地 RAG/repair context → multi-agent 生成/審視 → Codex review → 回灌 RAG** 的完整循環。

優先使用 `multi_ai_collaborate_with_learning`，讓 multi-agent 流程原生讀取本地學習資料；只有在 multi-ai server 不可用時，才退回手動呼叫 `search_patterns` / `generate_code`。

---

## 1. 任務拆解規則

收到任務後，先判斷規模：

| 規模 | 判斷標準 | 處理方式 |
|---|---|---|
| 小 | 單一函數 / 單一檔案 / 無依賴 | 直接交給本地模型，不拆 |
| 中 | 跨 2~3 個模組 / 有明確輸入輸出 | 拆成 3~5 個 subtasks |
| 大 | 跨系統 / 架構設計 / 不確定邊界 | 先釐清邊界，再拆 5~7 個 subtasks |

每個 subtask 格式：
```
- 輸入：（什麼資料、什麼格式）
- 任務：（做什麼）
- 輸出：（產出什麼、什麼格式）
- 驗收：（怎麼確認完成）
```

不要超過 7 個 subtasks。超過代表邊界沒劃清楚。

---

## 2. 何時查 RAG

在 multi-agent 模式下，預設不要自己手動查 RAG；改呼叫：

```
multi_ai_collaborate_with_learning(task=..., context=..., create_card=true, top_k=3)
```

它會自動透過 `lm-studio-mcp` 呼叫 `rag_stats`、`search_patterns`、`query_repair_cases`，並把本地 reviewed patterns / repair cases 注入 planner、implementers、synthesis。

以下情況**必須先呼叫 `search_patterns`**，再組 prompt：

- 任務類型曾經出現過（API wrapper、parser、CRUD、資料轉換等）
- 有特定技術限制（特定框架、語言版本、命名規範）
- 任務有「類似上次」的描述

以下情況**不需要查 RAG**，直接生成：

- 全新領域、無歷史 pattern 可參考
- 任務非常簡單（< 10 行）
- `rag_stats` 回傳 0

---

## 3. 何時交給本地模型

在 multi-agent 模式下，本地模型是 implementer 之一：

- `lmstudio` READY 時，優先把具體 code-generation subtask 派給 `lmstudio`
- 雲端/遠端 implementer 用來做替代方案、邊界條件、風險檢查
- planner / synthesis 可用任一 READY provider；若 Codex/Codex planner 未配置，允許 `nvidia_*` 或 `lmstudio` 接手 planning

呼叫 `generate_code` 的時機：

- subtask 已明確定義輸入輸出
- RAG context 已查（或確認不需要）
- 不是架構決策，是具體實作

**不要**把架構設計、技術選型、模糊需求直接丟給本地模型。先在 Codex 層釐清，再傳結構化任務。

---

## 4. Review 流程（Codex 主導，Codex 收尾）

### 為什麼讓 Codex review

- Codex 專門做 code review，比 Codex 自評更客觀
- 直接 review diff，不需要 Codex 先輸出 summary node（省 token）
- Codex 只負責讀 Codex 結論 → 做最終 Accept/Reject

### 標準流程

Multi-agent learning-aware 標準流程：

```
multi_ai_collaborate_with_learning
  → 套用/整理建議 patch
  → /codex:review
  → Accept/Revise/Reject
  → multi_ai_store_reviewed_pattern（僅 Accept 且可重用時）
```

`multi_ai_collaborate_with_learning` 只會產生 `learning_candidates`，狀態必須是 `pending_codex_review`；它**不得**直接回灌 RAG。

傳統單本地模型流程：

```
generate_code → write_code_to_file → /codex:review → 讀結論 → Accept/Reject
```

1. `generate_code(task, card_id=...)` — 取得 LM Studio 輸出
2. `write_code_to_file(code, path)` — 寫入目標檔案（讓 Codex 看到 diff）
3. `/codex:review` — Codex 審查 uncommitted changes
4. 讀 Codex 輸出，套用下方 checklist 做最終判斷

### Review checklist（讀 Codex 結論後確認）

#### Scope
- [ ] 只處理要求範圍內的內容
- [ ] 沒有修改不相關部分

#### Correctness
- [ ] Codex 無 critical / high severity 問題
- [ ] 邏輯正確，邊界處理符合預期
- [ ] 輸出符合 subtask 驗收標準

#### Format
- [ ] 格式正確（JSON / code / markdown）
- [ ] 欄位完整、命名一致

### Decision

| 決策 | 條件 | 動作 |
|---|---|---|
| **Accept** | Codex 無 critical issue，checklist 全過 | `multi_ai_store_reviewed_pattern` 或 `store_pattern` + `record_review(passed=True)` |
| **Revise** | Codex 有 medium issue，邏輯對但有改善點 | 修正後重跑 `/codex:review`，不回灌舊版本 |
| **Reject** | Codex 有 critical issue 或邏輯錯誤 | `record_review(passed=False)`，重新生成 |

### 何時跳過 Codex review

- 生成內容 < 10 行（太小，Codex overhead 不划算）
- 任務是 config / data / 非邏輯性內容
- `codex plugin` 未安裝（fallback 到 Codex 自評）

Fallback 自評標準：同 Scope / Correctness / Format checklist。

---

## 5. 輸出格式規範

每次完成任務，固定輸出：

```
## Task breakdown
- Subtask 1: [輸入] → [任務] → [輸出]
- Subtask 2: ...

## Codex review summary
- Severity: none / low / medium / critical
- Issues: （列出 Codex 指出的問題）
- Verdict: pass / fail

## Final decision
Accept / Revise / Reject

## Reusable pattern（僅 Accept 時填寫）
- task: 描述這段程式做什麼（泛化，不要寫具體任務名稱）
- pattern: 可重用的核心邏輯摘要
```

---

## 6. 回灌標準

通過 review 後，判斷是否呼叫 `store_pattern`：

**值得回灌**：
- 解法不顯而易見（有特定技巧或踩過坑）
- 可在其他任務重複使用（框架整合、轉換邏輯、驗證模式）
- 解決過特定限制（版本相容、效能問題）
- Codex review 給 "no issues" 或 "low severity only"

**不回灌**：
- Codex 有任何 medium 以上 issue（就算修了也不存）
- 過於任務特定（hard-coded ID、業務邏輯）
- 太簡單（標準 CRUD、< 10 行）
- 已有非常相似的 pattern（`find_duplicate` 會自動擋）

`store_pattern` 的 `task` 欄位要泛化，不寫具體任務名稱。

在 multi-agent 模式下，優先使用：

```
multi_ai_store_reviewed_pattern(
  task="泛化後的可重用任務描述",
  code="通過 Codex review 的最小可重用程式碼/片段",
  review_decision="accept",
  note="Codex review summary",
  metadata={"source":"lm-orchestrator","lang":"..."},
  test_command="可選：實際跑過的測試命令",
  working_dir="可選：測試工作目錄",
  card_id="可選：multi_ai_collaborate_with_learning 建立的 kanban card"
)
```

這個 wrapper 會先呼叫 `store_pattern`，再呼叫 `record_review(passed=True)`。如果 `review_decision` 不是 `accept`，不得存入 RAG。
