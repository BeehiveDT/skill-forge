---
name: agri-ship
description: Ship current changes end-to-end by branching, committing, pushing, and opening a PR.
disable-model-invocation: true
metadata:
  author: Lucas Yang
  version: "2026.12.01"
---

# agri-ship

依序執行以下步驟，每步完成後才進入下一步。任一步驟失敗、中斷或需要使用者輸入時，立即停下並回報（已在工作分支上時，步驟 1 維持原分支視為完成）：

1. 呼叫 `agri-branch` skill。
2. 呼叫 `agri-commit` skill。
3. 執行 `git push -u origin HEAD` 推送目前分支。
4. 呼叫 `agri-pr` skill。
