---
template: doc
lang: zh-Hant
title: 我為什麼選 ORCA：跨主機管理多個 AI agent 的實戰
subtitle: 盧盈良分享用 ORCA 同時管三台 Windows、兩台 Mac 的設定，含 BOT 與專案的區別、SSH 與 Orca Server 怎麼選。
file: orca-multi-host-agents
原作者: 盧盈良
建頁日期: 2026-12-26
---
作者工作常在不同地點移動，要同時管多台主機與多個專案。他習慣本地端直接作業、當下部署當下驗證，所以選 ORCA 跨主機、跨平台操作各種 agent CLI。

## 出處與作者
```kv cols=2
原作者: 盧盈良
出處: [Facebook 原文](https://www.facebook.com/groups/370373691623694/permalink/1545056734155378/)
原文日期: 2026-12-20
建頁日期: 2026-12-26
* 社團: 公開社團「疑難雜症的資訊秘密」。作者一句話定位：ORCA = Hermes + herder，既是 agent 管理工具，也能直接當 BOT。
```

## 一句話結論
ORCA 是開源（MIT）桌面 IDE，能同時開好幾個 coding agent 並行工作，跑在你自己的帳號與機器上；它本身不提供模型，也不是代管主機服務。

## ORCA 是什麼
- 支援各種 agent CLI：Claude Code、Codex、Gemini CLI、Antigravity、Cursor、Copilot、OpenCode 等，能在終端機跑就能用。
- 工作互不干擾：每個任務有自己的 git worktree，獨立分支與檔案，多 agent 並行不互相覆蓋。
- 平台：macOS、Windows、Linux，另有 iOS 與 Android 手機 App。

## BOT 與專案的區別
一句話：BOT 決定「誰」來做而且記得以前的事；專案決定在「哪裡」做。

| | BOT | 專案（Project） |
| --- | --- | --- |
| 是什麼 | 長期存在的 agent，有身分、有記憶 | 程式碼範圍，一個 git repo 或一組 repo |
| 存放 | 一台電腦上的一個資料夾 | orca.yaml 與專案設定（MCP、secrets、共用目錄） |
| 核心檔案 | SOUL.md 寫它是誰、怎麼做事；MEMORY.md 是它維護的記憶，都是 Markdown 可直接改 | 專案設定檔 |
| 工作來源 | 對話、Slack、GitHub、Linear、排程、webhook | 你手動開工作區、選 agent |
| 怎麼做事 | 派 worker 到新 worktree 改程式，PR 回報給 BOT，不動你手上的碼 | 每個工作區有自己的終端機與 agent session |

### 用 BOT 的注意
- BOT 只在所在電腦開機連網時運作；關機期間 Slack、GitHub、Linear 的請求最多等一天。
- BOT 預設完全權限。別人也能指派工作給它時，建議改「Ask for approval」，執行前先問你。

## 遠端連線：SSH 與 Orca Server
關鍵差別是 ORCA 的主體跑在哪一台。

| | SSH | Orca Server（Beta） |
| --- | --- | --- |
| 主體位置 | 留在你的筆電，遠端只放 worktree 跑 agent | 遠端就是完整 ORCA，筆電手機瀏覽器只是畫面 |
| 遠端準備 | 能 SSH、有 git；首次連線自動裝背景服務 | 遠端裝 ORCA 並在那台登入各 CLI，筆電登入不帶過去 |
| 斷線後 | agent 與遠端終端機繼續跑，重連自動接回 | agent 繼續跑，重開回到原分頁畫面 |
| 適合 | 已有 Linux VPS 或開發機 | 另一台本來就在跑 ORCA，或要常駐主機給手機與自動化 |

- 連線安全：Orca Server 建議走 Tailscale 或區網，不要直接開公網；存取連結等同密碼，不要外流。
- 想讓 BOT 跑遠端：官方文件只說 BOT 可放「這台電腦」或「已配對的 Orca Server」，看起來要用 Orca Server。

### 最重要的坑
同一台主機，兩種連法是兩個不同的 ORCA。SSH 連的是本機 ORCA 在遠端裝的背景服務；Orca Server 連的是那台主機本來裝好的 ORCA。兩邊專案、工作區、終端機、session 各自獨立不互通。建議同一台主機固定一種連法，不然會找不到自己開過的工作區。

## 作者的設定分享
### 主機連線模式
- 每台都裝 ORCA，只把一兩台當核心工作機，由核心機連其他所有主機。
- 主要用 Orca Server：遠端「設定 → 遠端主機 → 此電腦 → 管理 → 建立連結」，把連結貼到核心機「設定 → 遠端主機 → 新增伺服器」。
- 之後在核心機開 ORCA，就能同時控制所有主機的終端機與 CLI。

### 專案階層與工作區
- 作者習慣按主機分類。一次顯示所有主機專案時階層會消失（不確定是不是 bug），解法是多設一個假的 SSH 遠端主機、設好不用，只勾真正的主機，階層就保留。
- 不習慣預設 worktree：在「工作區選項 → 篩選條件」勾「隱藏休眠項」與「預設分支除外」，新工作空間就能直接選在 main 底下作業。

### 手機操作
- 手機直接連核心工作機，BOT 與專案同步，人在外面也能操作。
- 配對：核心機「設定 → 遠端主機」叫出 QR code，手機 App 掃描完成。
- 提醒：工作機要保持開機、連網、不能睡眠；QR code 是進主機的鑰匙，不要截圖分享。

## 資源連結
- [Facebook 原文（盧盈良）](https://www.facebook.com/groups/370373691623694/permalink/1545056734155378/)

本頁為摘要整理，著作權屬原作者。完整內容請回 [Facebook 原文](https://www.facebook.com/groups/370373691623694/permalink/1545056734155378/) 閱讀。
