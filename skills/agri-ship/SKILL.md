---
name: agri-ship
description: Ship current changes end-to-end by branching, committing, pushing, and opening or updating a PR.
disable-model-invocation: true
metadata:
  author: Lucas Yang
  version: "2026.12.01"
---

# agri-ship

依序執行以下步驟，每步完成後才進入下一步。任一步驟失敗、中斷或需要使用者輸入時，立即停下並回報（已在工作分支上時，步驟 1 維持原分支視為完成）：

1. 呼叫 `agri-branch` skill。
2. 用 `gh pr view --json state` 檢查目前分支的 PR 狀態；若為 `MERGED` 或 `CLOSED`，失敗並停止回報。
3. 呼叫 `agri-commit` skill。
4. 執行 `git push -u origin HEAD` 推送目前分支。
5. 依步驟 2 的 PR 狀態處理 PR：
   - `OPEN`：讀取 `agri-pr` skill，依其規範用 `gh pr edit` 更新 PR 標題與 body。
   - 無 PR：呼叫 `agri-pr` skill 建立 PR。
