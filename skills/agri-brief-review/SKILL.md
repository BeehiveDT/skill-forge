---
name: agri-brief-review
description: Review product briefs in docs/brief/ for direction-changing flaws and check implementation for conflicts with product intent.
disable-model-invocation: true
metadata:
  author: Lucas Yang
  version: "2026.12.09"
---

# Product Brief Review

快速檢查 product brief 是否有會誤導開發方向的嚴重問題，並確認現有實作沒有與產品意圖明顯相悖。只審查與建議；修改 brief 或程式碼需使用者明確要求。

判斷門檻：**以整份 brief 的通篇脈絡為準，只報「讀完後仍會讓開發做錯方向或白做」的嚴重問題；寧漏勿濫，沒有重大問題就直接回報通過。**

1. 讀取 `docs/brief/` 下的所有 brief，通盤掌握目標、範圍、例外與明確限制。
2. 檢查 brief 本身是否有「讀完整份仍無法消解」的重大矛盾，或會讓不同人做出相反方向的歧義。保留人話寫作；已有例外或補充說明的不算矛盾，技術選型、實作細節、營運／上線門檻與尚未決定的事項一律不干預。
3. 對照現有實作，只指出與 brief 明顯相悖的衝突。未實作、階段性未開放（如 feature flag）、範例草圖或文案措辭差異都不算衝突；超出本專案靜態檢查範圍的項目直接略過。
4. 輸出僅含「已確認衝突」與「待釐清事項」（僅放會卡住方向的盲區，沒有就省略該區塊）。每項附 brief 原文與位置、影響及建議；實作衝突另附程式碼位置與證據。結尾以一句話說明本次審查範圍。
