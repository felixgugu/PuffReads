---
template: doc
lang: zh-Hant
title: Orca：給每個 coding agent 一個 worktree，平行跑不踩檔案
subtitle: mrpotatotech 介紹開源 agent IDE Orca：每個 agent 一個獨立 git worktree，用你自己的 Claude Code、Codex 訂閱平行工作，在 Slack 交代 bot，回來就是一個測好的 PR。
file: orca-parallel-agents
原作者: mrpotatotech（@mrpotatotech）
建頁日期: 2026-12-23
---
同時跑好幾個 coding agent，最怕它們在同一個 repo 裡互相踩檔案。mrpotatotech 介紹的 Orca 用獨立 worktree 解這個問題；本頁整理原文重點，並對照 GitHub repo 的 README 查證星數、授權與功能。

## 出處與作者
```kv cols=2
原作者: mrpotatotech（@mrpotatotech）
出處: [Threads 原文](https://www.threads.com/@mrpotatotech/post/DhPNrH3Di4B)
原文日期: 2026-12-21
建頁日期: 2026-12-23
* 專案: [stablyai/orca](https://github.com/stablyai/orca)，MIT 授權；原文稱累積 202,641 星，本頁 2026-12-23 查證為 204,799 星、13,285 forks，repo 建立於 2026-03-17。
```

## 一句話結論
Orca 是開源的 agent IDE，核心做法是給每個 agent 一個獨立的 git worktree。Claude Code、Codex 等 CLI agent 平行工作，互不干擾。用的是你自己原本的訂閱，不用另外買額度。還能在 Slack 或 GitHub 上交代 bot 做事，回來就是一個測好的 PR。

## 怎麼運作
```flow
交代任務（Slack / GitHub / 手機） -> bot 在自己的 worktree 開工 -> 平行跑多個 agent -> 回來審 diff 與 PR
```
- 每個 agent 一個 worktree：檔案隔離，不會互相覆寫，任務可以真正同時進行。
- Bring your own everything：Claude Code 或 Codex、本機或遠端機器、工具，全部用你原本那套。
- 大任務可以交給一個 agent 拆分，它再啟動 worker agents 在各自的 workspace 做，最後把結果收回來。
- 遠端執行：配對 Remote Orca Server、SSH host，或給 worktree 一台 cloud VM。筆電睡著，agent 繼續跑。
- 手機 app 配對後，agent 需要你時會通知你，你可以直接在手機回覆、推進工作。

## 主要功能
| 功能 | 做什麼 |
| --- | --- |
| Orca Bots | 在 Slack、Linear 或 GitHub 交代 bot 修 bug，回來是測好的 PR；用你自己的 Claude Code 或 Codex 跑 |
| Chat 或 Terminal | 同一個 agent 可以在 Chat UI 或原始 CLI 之間切換，不丟 context |
| 平行 Worktrees | 快速把任務拆進隔離環境，多個 agent 並排工作 |
| 審查 AI 產出 | 看 diff、在確切行數上留註解，把聚焦的回饋送回 agent |
| Git 整合 | 從 diff 草擬 commit message 與 PR，失敗的檢查或 review 意見直接送回 agent 修 |
| GitHub 與 Linear | 任務集中看，準備好就為每個任務開 workspace |
| Orca CLI | 你能在 Orca 做的事，agent 也能用 CLI 做：建 worktree、啟動 worker、排程自動化 |
| Design Mode | 在 Orca 瀏覽器點任何元素，複製它的 HTML、樣式與 selector 貼給 agent |
| 排程與觸發 | bot 可以每週一早上跑，或在 PR 開啟、檢查失敗、webhook 觸發時跑 |
| Bot 記憶 | bot 的 soul 與 memory 是純 Markdown 檔（`SOUL.md`、`MEMORY.md`），你可以直接讀改 |

## 支援哪些 agent
README 說法是支援任何 CLI agent：能在 terminal 跑，就能在 Orca 跑。清單包括 Claude Code、Codex、Grok、Cursor、GitHub Copilot、OpenCode、Amp、Cline、Goose、Kilo Code、Kimi、Qwen Code 等數十個。原文特別點名 Claude Code 與 Codex。

## 安裝
- 桌面版支援 macOS、Windows、Linux，從 [orca.dev](https://orca.dev) 下載。
- macOS 也可用 Homebrew：`brew install --cask stablyai/orca/orca`。注意要用完整名稱，單寫 `orca` 是另一個無關的 Plotly cask。
- 手機版有 iOS 與 Android，配對桌面版後監控與指揮 agent。

## 注意事項
```callout warn 平行跑的代價先算好
原文提醒：平行跑幾個 agent，訂閱用量就跟著乘幾倍。開工前先算好額度，不要月底才發現爆掉。README 有 Usage & Accounts 功能，可以看用量與重置時間，也能切換帳號。
```
- 本頁未實測 Orca，功能描述來自原文與 README，實際體驗以官方文件為準。
- README 有 privacy 與 telemetry 說明，寫明收集哪些匿名使用資料與如何退出，裝之前值得先看。
- 專案更新很快，README 自承功能清單永遠落後，changelog 才是真正的清單。

## 資源連結
- [Threads 原文](https://www.threads.com/@mrpotatotech/post/DhPNrH3Di4B)
- [stablyai/orca GitHub repo](https://github.com/stablyai/orca)
- [Orca 官網與下載](https://orca.dev)

本頁為精讀整理，著作權屬原作者 mrpotatotech 所有，完整內容請見[原文](https://www.threads.com/@mrpotatotech/post/DhPNrH3Di4B)。
