---
template: doc
lang: zh-Hant
title: HexStrike AI：讓 AI Agent 自己跑滲透測試
subtitle: Otto Scope 介紹 HexStrike AI MCP server，AI 直接驅動 150 多種資安工具，授權範圍內才可用。
file: hexstrike-ai-mcp
原作者: Otto Scope（@otto.scope）
建頁日期: 2026-12-20
---
原本以為 AI 只能寫程式，現在它已經會自己做滲透測試。Otto Scope 介紹 HexStrike AI，一個讓 AI Agent 直接驅動資安工具的 MCP server。

## 出處與作者
```kv cols=2
原作者: Otto Scope（@otto.scope）
出處: [Threads 原文](https://www.threads.com/@otto.scope/post/DhKiDbvG1tk)
原文日期: 2026-12-20
建頁日期: 2026-12-20
* 專案: [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)，MIT 授權，2025-07-10 建立，2026-12-20 查得約 16,015 stars。
```

## 一句話結論
它把「手動下指令、看結果、再餵回 AI」的循環自動化。對 Bug Bounty 與資安研究方便，但只能在授權範圍內測試。

## 它做什麼
- MCP server，讓 Claude、GPT、Copilot 這類 AI Agent 直接驅動 150 多種資安工具。
- 內建 12 個以上的自主 Agent，能自動執行漏洞掃描。
- 涵蓋 Web、API 與 CVE 情資，攻擊面廣。
- 帶 LRU 快取與即時監控，執行不卡。

## 為什麼方便
- 以前是人下指令、看輸出、再貼回給 AI 分析，一輪一輪來。
- 現在 Agent 自己呼叫工具、讀結果、決定下一步，循環自動跑。
- 適合 Bug Bounty、資安研究這類需要大量工具串接的工作。

## 邊界與提醒
- 只能在授權範圍內測試，例如自己的系統、已授權的滲透測試、Bug Bounty 範圍內目標。
- 未經授權對他人系統掃描或攻擊，可能觸法，工具越自動化風險越大。
- 自主 Agent 會自己決定下一步，執行前先確認目標範圍與停止條件，避免掃出界。

## 資源連結
- [Threads 原文（Otto Scope）](https://www.threads.com/@otto.scope/post/DhKiDbvG1tk)
- [GitHub 專案 0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)

本頁為摘要整理，著作權屬原作者；完整內容請回 [Threads 原文](https://www.threads.com/@otto.scope/post/DhKiDbvG1tk) 閱讀。
