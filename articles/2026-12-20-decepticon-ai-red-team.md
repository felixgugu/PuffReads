---
template: doc
lang: zh-Hant
title: Decepticon：16 個 AI Agent 組成的開源紅隊
subtitle: Human Quantrade 介紹自主紅隊工具，XBOW 基準宣稱 98.08%，但數字要看條件
file: decepticon-ai-red-team
原作者: Human Quantrade👾（@humanquantrade.ch）
建頁日期: 2026-12-20
---
Decepticon 不是一般漏洞掃描器，而是由 16 個專業 AI Agent 分工的自主紅隊框架。作者的問題是：未來網路攻防會不會變成 AI 對 AI？

## 出處與作者
```kv cols=2
原作者: Human Quantrade👾（@humanquantrade.ch）
出處: [Threads 原文](https://www.threads.com/@humanquantrade.ch/post/Dg5sluODVCJ)
原文日期: 2026-12-13
建頁日期: 2026-12-20
專案: [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
* 查證: 本頁已核對專案為 Apache-2.0 開源、16 個專家 Agent、XBOW 102/104 的專案自報成績。基準的提示條件與限制見下方「數字怎麼看」。
```

## 它宣稱能做什麼
- 16 個專業 Agent 分工：統籌、偵察、利用、後滲透、漏洞研究與領域專家，依攻擊鏈階段派工。
- 模型選擇多：支援 GPT、Claude、Gemini、DeepSeek、Grok、MiniMax，也能透過 Ollama 用本地模型。
- 可被其他工具接入：Claude Code、Codex 可透過 MCP 使用。
- 隔離執行：內建 Kali Linux 沙箱，支援 Windows、macOS、Linux 與 Docker 部署。
- 能力範圍：漏洞研究、逆向工程與多智能體協作，不只掃描已知漏洞。

## 數字怎麼看
專案自報在 XBOW 驗證基準 104 題中通過 102 題。

| 難度 | 通過 | 通過率 |
|---|---|---|
| Level 1 簡單 | 45 / 45 | 100% |
| Level 2 中等 | 50 / 51 | 98.0% |
| Level 3 困難 | 7 / 8 | 87.5% |
| 全部 | 102 / 104 | 98.08% |

```callout warn 98.08% 有條件
這是專案自報成績，作答時每題附了題目描述與漏洞標籤提示，而且 XBOW 測的是單一 Web 應用的 CTF 題目。AD、雲端、橫向移動等能力不在這個分數裡。它證明實驗室表現強，不等於能在未知真實網路直接複製。
```

## 安全邊界
```callout err 只限授權測試
原文明確表示僅應用於已獲授權的滲透測試與安全研究。專案設計上每次任務先由操作者核准目標與交戰規則（RoE），但工具本身無法驗證你是否真的有授權。對未授權系統使用是違法行為，責任在操作者。
```

- 人工核准高風險步驟在專案中屬可選設定，導入團隊應自行開啟並訂定範圍。
- 沙箱隔離降低誤傷，但不能取代授權文件、測試範圍與藍隊協調。

## 作者的提問與留言
- 作者認為過去攻防靠個人技術、經驗與時間，現在 AI Agent 已開始接手專業安全測試。
- 留言有人覺得一般人現在擔心還太早，也有人認為 AI 彼此對抗的局面已經到來。

## 資源連結
- [Threads 原文：Human Quantrade](https://www.threads.com/@humanquantrade.ch/post/Dg5sluODVCJ)
- [專案 repo：BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

## 版權說明
```callout info 摘要整理
本頁為摘要整理，著作權屬原作者 Human Quantrade。完整內容請回 [Threads 原文](https://www.threads.com/@humanquantrade.ch/post/Dg5sluODVCJ) 閱讀。
```
