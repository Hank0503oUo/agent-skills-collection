---
name: copilot-planning-with-files
description: 使用持久化的 markdown 文件進行任務規劃、進度追蹤和知識存儲 (Copilot 版本)
---

# Planning with Files

**用途**: 使用持久化的 markdown 文件進行任務規劃、進度追蹤和知識存儲

## 核心原則

```
Context Window = RAM (揮發性、有限)
文件系統 = 磁盤 (持久性、無限)

→ 重要的事情都寫入文件
```

## 三文件模式

對於每個複雜任務，創建三個文件：

```
task_plan.md      → 追蹤階段和進度
findings.md       → 存儲研究和發現
progress.md       → 會話日誌和測試結果
```

## 文件模板

### task_plan.md 結構
```markdown
# Task: [任務名稱]

## Goal
[清楚陳述目標]

## Phases
- [ ] Phase 1: [描述]
  - Status: not_started
  - Files: []
- [ ] Phase 2: [描述]
  - Status: not_started
  - Files: []

## Decisions Made
| Decision | Rationale | Date |
|----------|-----------|------|

## Errors Encountered
| Error | Attempt | Resolution |
|-------|---------|------------|

## Context
[相關背景資訊]
```

### findings.md 結構
```markdown
# Research Findings

## Key Discoveries
- [發現 1]
- [發現 2]

## Research Notes
### [主題]
[詳細筆記]

## References
- [來源 1]
- [來源 2]
```

### progress.md 結構
```markdown
# Progress Log

## [日期時間]
### Actions Taken
- [動作 1]
- [動作 2]

### Results
- [結果 1]
- [結果 2]

### Next Steps
- [下一步 1]
- [下一步 2]
```

## 關鍵規則

### 1. 先創建計劃
在沒有 `task_plan.md` 的情況下，絕不開始複雜任務。

### 2. 2-動作規則
> "每進行 2 次查看/瀏覽/搜索操作後，立即將關鍵發現保存到文本文件。"

### 3. 決策前先讀取
在做出重大決策之前，讀取計劃文件。這可以讓目標保持在注意力窗口中。

### 4. 行動後更新
完成任何階段後：
- 標記階段狀態：`not_started` → `in_progress` → `complete`
- 記錄遇到的任何錯誤
- 註明創建/修改的文件

### 5. 記錄所有錯誤
每個錯誤都進入計劃文件。這樣可以建立知識並防止重複。

### 6. 從不重複失敗
在嘗試之前檢查錯誤日誌。如果某件事失敗了 3 次，記錄並尋求不同的方法。

## 何時使用

**自動觸發**（這些情況下主動提議使用此技能）：
- 複雜的多步驟任務（>5 個工具調用）
- 研究項目
- 代碼重構
- 調試會話
- 功能實現
- 文檔撰寫項目

**手動調用**：
- 用戶可以說 "使用 planning-with-files" 或 "創建任務計劃"

## 工作流程

1. **檢查現有計劃**: 先檢查是否已存在 `task_plan.md`
2. **創建計劃文件**: 如果不存在，使用模板創建
3. **創建支持文件**: 創建 `findings.md` 和 `progress.md`
4. **執行階段**: 逐步執行任務
5. **定期更新**: 在每個重要步驟後更新文件
6. **完成檢查**: 確保所有階段都標記為完成

## 命令示例

```bash
# 開始新任務
"幫我重構這個模塊，使用 planning-with-files"

# 繼續現有任務
"繼續 task_plan.md 中的任務"

# 檢查進度
"顯示當前任務的進度"
```

## 與 Doc Co-Authoring 的結合

這兩個技能可以結合使用：
- 使用 **planning-with-files** 管理整體論文項目的進度
- 使用 **doc-coauthoring** 撰寫每個章節的具體內容
- 在 `task_plan.md` 中追蹤章節完成狀態
- 在 `findings.md` 中存儲研究資料和參考文獻
