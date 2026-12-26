---
template: doc
lang: zh-Hant
title: 專案規則檔三層拆檔：主檔 30 行、SOP 進技能、審查進子代理
subtitle: Taiwan 🇹🇼 A Country（@chouhsinyo）分享：規則檔寫到兩三百行後 AI 反而漏看紅線，解法是三層拆檔，附可複製骨架。
file: three-layer-rules-files
原作者: Taiwan 🇹🇼 A Country（@chouhsinyo）
建頁日期: 2026-12-26
---
很多人把部署步驟、審查清單、寫扣 SOP 全塞進專案規則檔。寫到兩三百行後，AI 反而越寫越常漏看紅線。最穩的解法是「三層拆檔」。

## 出處與作者
```kv cols=2
原作者: Taiwan 🇹🇼 A Country（@chouhsinyo）
出處: [Threads 原文](https://www.threads.com/@chouhsinyo/post/DhW5p1ikdoh)
原文日期: 2026-12-24
建頁日期: 2026-12-26
* 形式: 原文加作者 2 則留言，骨架與參數都在留言裡，本頁一併整理。
```

## 一句話結論
常駐的留主檔、按需的拆技能、唯讀審查移子代理。規則檔越短，紅線越不會被漏看。

## 三層拆檔
| 層 | 放什麼 | 重點 |
| --- | --- | --- |
| 1 專案規則主檔 | 只留 30 行內的常駐紅線與測試指令 | 每次都載入，所以要短 |
| 2 .claude/skills/ 技能 | 多步驟 SOP，按需載入 | 用到才吃額度，支援 /技能名 呼叫 |
| 3 .claude/agents/ 子代理 | 要大量讀檔或鎖成唯讀審查的任務 | 獨立上下文，工具可鎖唯讀 |

## 可複製骨架一：按需技能
放在 `.claude/skills/pr-check/` 底下，準備發 PR 時觸發：

```yaml
---
description: 檢查 git diff 並標出缺測試與高風險邊界。準備發 PR 時觸發。
---
1. 執行 git diff HEAD 看改動。
2. 抓出硬編碼密鑰、漏處理例外或未測路徑，先列清單不直接改檔。
```

## 可複製骨架二：唯讀子代理
放在 `.claude/agents/` 底下，工具鎖成唯讀：

```yaml
---
name: code-reviewer
tools: ["Read", "Grep", "Glob"]
---
只讀 diff 抓競態與邏輯漏洞，限 10 行內回報。
```

## 高風險技能的小參數
技能涉及部署或高風險動作時，在 YAML 標頭補一行：

```yaml
disable-model-invocation: true
```

這樣系統只允許你手動輸入斜線指令時觸發，不讓代理自己決定執行。

## 怎麼判斷該拆去哪一層
- 每個任務都要遵守的紅線、測試指令：留主檔，而且壓在 30 行內。
- 有固定步驟、偶爾才用的 SOP（部署、發 PR 檢查）：拆技能。
- 要讀很多檔、只出結論不改檔的審查：移子代理，工具鎖唯讀。
- 會動到正式環境的動作：技能加 disable-model-invocation，只准手動觸發。

## 資源連結
- [Threads 原文](https://www.threads.com/@chouhsinyo/post/DhW5p1ikdoh)
- [Claude Code 官方技能指南](https://code.claude.com/docs/en/skills)

本頁為摘要整理，著作權屬原作者。完整內容請回 [Threads 原文](https://www.threads.com/@chouhsinyo/post/DhW5p1ikdoh) 閱讀。
