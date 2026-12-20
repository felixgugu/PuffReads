---
template: doc
lang: zh-Hant
title: fastsh：Windows 跑程式 Agent 快 176 倍？
subtitle: rain.snoopy 介紹上線兩週破 2,675 星的開源工具 fastsh，數字驚人，但要分清是怎麼測的。
file: fastsh-windows-agent
原作者: rain.snoopy（@rain.snoopy）
建頁日期: 2026-12-20
---
在 Windows 用 Claude Code 或 Antigravity 寫程式，總覺得比 Mac 慢？rain.snoopy 介紹了一個新工具 fastsh，宣稱能治好 Windows 上 Agent 的卡頓。本頁整理貼文主張，並對照專案本身查證。

## 出處與作者
```kv cols=2
原作者: rain.snoopy（@rain.snoopy）
出處: [Threads 原文](https://www.threads.com/@rain.snoopy/post/DhJv1l-mp5b)
原文日期: 2026-12-19
建頁日期: 2026-12-20
* 專案: [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)，2026-12-06 建立，MIT 授權，Rust 開發。2026-12-20 查得 2,682 stars、181 forks，與貼文說的 2,675 星相符。
```

## 一句話結論
fastsh 是一支獨立的 Rust `.exe`，讓 Agent 的命令送進一個常駐程式執行，省掉每次開新 Shell 的成本。速度數字來自作者自己的基準測試，尚無獨立驗證。

## 它解決什麼問題
- Agent 每呼叫一次工具，Windows 就要新開一個 Shell 程序，啟動成本高。
- 背景子程序的 pipe 有時不結束，造成 25 到 60 秒的假死等待。
- fastsh 常駐執行，Agent 透過 MCP 把命令送進來，跑完立刻回傳。
- 內建 59 個常用命令，例如 rg、fd、awk、jq、sed、diff，直接在程序內執行，不生子程序。
- 附 64 MB 記憶體快取，搜尋重複查詢更快。

## 宣稱的數字（作者自測）
| 測試 | 原生 Windows | fastsh | 宣稱提升 |
| --- | --- | --- | --- |
| 50 個微命令 | 6.34 秒 | 1.70 毫秒 | 約 3,730 倍 |
| 6 個真實工作負載 | 40.12 秒 | 228 毫秒 | 176 倍 |
| Claude Code CLI 22 項檢查 | 39.1 秒 | 21.3 秒 | 1.8 倍，API 費用省 48% |
| Antigravity 同一任務 | 61.5 秒 | 28.7 秒 | 工具時間 38.0 秒降到 2.0 秒 |

## 數字要怎麼讀
- 微命令的倍數先天就大：程序內建命令對上新開 PowerShell，本來就省掉程序建立。
- 176 倍那組含一段 25 秒的 pipe 卡死；作者自己註明，扣除後約 100 倍。
- 貼近真實使用的整體任務，牆鐘時間約快 1.7 到 2.9 倍，不是百倍。
- 省 48% 費用來自工具呼叫次數從 11 次降到 2 次，是單一任務的結果。
- 目前沒有第三方獨立重測。數字可當方向參考，不要當保證。

## 相容性與安裝
- 支援 Windows 10／11，x86_64 與 ARM64 兩種版本。
- 宣稱相容 23 種 AI 客戶端，包含 Claude Code、Cursor、Codex CLI、Antigravity、Windsurf 等。
- 安裝可先預覽再執行，設定檔會留備份，不動既有 MCP 伺服器；可完整解除安裝。
- 二進位檔在 GitHub Actions 編譯，但尚未 Authenticode 簽章，SmartScreen 可能跳一次提示。下載後應核對 SHA256SUMS。

## 安全提醒
- `--root` 只是內建命令的檔案系統圍欄，不是作業系統沙箱。
- 外部程式以你的使用者權限執行。跑不可信的程式碼，請用虛擬機或 Windows Sandbox。
- 它是上線約兩週的新專案，星數衝很快，但成熟度仍待時間驗證。

## 資源連結
- [Threads 原文（rain.snoopy）](https://www.threads.com/@rain.snoopy/post/DhJv1l-mp5b)
- [GitHub 專案 QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)

本頁為摘要整理，著作權屬原作者；完整內容請回 [Threads 原文](https://www.threads.com/@rain.snoopy/post/DhJv1l-mp5b) 閱讀。
