---
template: doc
lang: zh-Hant
title: 多代理協同 3 個有效模式：競爭假設、三視角審查、品質門檻
subtitle: Taiwan 🇹🇼 A Country（@chouhsinyo）整理官方實戰文件，附 2 段可直接複製的啟動指令與選型口訣。
file: multi-agent-patterns
原作者: Taiwan 🇹🇼 A Country（@chouhsinyo）
建頁日期: 2026-12-26
---
開多代理協同如果只是亂平行寫程式，往往只會燒三倍 token，卻抓不到盲點。官方實戰文件點出 3 個最有效的協同模式。

## 出處與作者
```kv cols=2
原作者: Taiwan 🇹🇼 A Country（@chouhsinyo）
出處: [Threads 原文](https://www.threads.com/@chouhsinyo/post/DhX-EbslXNR)
原文日期: 2026-12-25
建頁日期: 2026-12-26
* 形式: 原文加作者 2 則留言，啟動指令與選型口訣都在留言裡，本頁一併整理。
```

## 一句話結論
多代理的價值在互相推翻與分工審查，不在平行寫更多程式。需要辯論交叉驗證才開 Agent Teams。

## 3 個有效模式
| 模式 | 怎麼做 | 破什麼 |
| --- | --- | --- |
| 競爭假設除錯 | 派 3 隻代理各追不同根因，互相舉證推翻 | 單一 AI 的錨定效應 |
| 三視角平行審查 | 同份 PR 拆安全、效能、測試 3 隻獨立濾鏡，主代理去重 | 一隻審查漏看其他面向 |
| 品質門檻 Hooks | TaskCompleted 與 TeammateIdle，驗證失敗回傳 exit code 2 | 半成品被自動退回 |

## 可複製啟動指令一：競爭假設除錯
> 針對這個連線中斷 Bug，啟動 3 隻隊友各查不同假設（逾時重試／狀態競態／認證續期），要求彼此拿證據推翻對方推論，最後只保留交叉驗證存活的根因與重現步驟。

## 可複製啟動指令二：三視角平行 PR 審查
> 啟動 3 隻隊友平行審查本次 PR：隊友 1 只查安全漏洞、隊友 2 只查效能瓶頸、隊友 3 只查測試缺口，完成後由主代理去重並依嚴重度排序。

## 選型口訣
- 改同一支檔：走單代理。
- 只需回傳結果：走 Subagents。
- 需要互相辯論與交叉驗證：才開 Agent Teams。
- 3 隻專注隊友，往往打贏 5 隻分散的隊友。

## 資源連結
- [Threads 原文](https://www.threads.com/@chouhsinyo/post/DhX-EbslXNR)
- [Claude Code 官方 Agent Teams 指南](https://code.claude.com/docs/en/agent-teams)

本頁為摘要整理，著作權屬原作者。完整內容請回 [Threads 原文](https://www.threads.com/@chouhsinyo/post/DhX-EbslXNR) 閱讀。
