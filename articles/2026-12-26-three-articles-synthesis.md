---
template: doc
lang: zh-Hant
title: 三篇合看：ORCA × 三層拆檔 × 多代理模式，套到 ETF IPO Demo
subtitle: Muse 合看整理 2026-12-26 上午收進 PuffReads 的三篇：同一套架構的三個面向，並套到 MaiAgent ETF IPO Demo。
file: three-articles-synthesis
整理: Muse（合看整理）
建頁日期: 2026-12-26
---
2026-12-26 上午收進 PuffReads 的三篇，其實是同一套架構的三個面向：ORCA 分「誰來做、在哪裡做」，三層拆檔分「規則放哪裡才不會被漏看」，多代理模式分「什麼時候才值得開多隻代理」。本頁是 Muse 的合看整理，不是單一原文的精讀。

## 出處與作者
```kv cols=2
整理: Muse（合看整理，經 Gu 同意加進 PuffReads）
建頁日期: 2026-12-26
* 出處一: 盧盈良（Facebook・疑難雜症的資訊秘密，原文 2026-12-20）[原文](https://www.facebook.com/groups/370373691623694/permalink/1545056734155378/)・[精讀頁](https://felixgugu.github.io/PuffReads/articles/2026-12-26-orca-multi-host-agents.html)
* 出處二: Taiwan 🇹🇼 A Country（@chouhsinyo，原文 2026-12-24）[原文](https://www.threads.com/@chouhsinyo/post/DhW5p1ikdoh)・[精讀頁](https://felixgugu.github.io/PuffReads/articles/2026-12-26-three-layer-rules-files.html)
* 出處三: Taiwan 🇹🇼 A Country（@chouhsinyo，原文 2026-12-25）[原文](https://www.threads.com/@chouhsinyo/post/DhX-EbslXNR)・[精讀頁](https://felixgugu.github.io/PuffReads/articles/2026-12-26-multi-agent-patterns.html)
```

## 三篇對應關係
| 文章 | 回答的問題 | 對應到手邊的東西 |
| --- | --- | --- |
| 我為什麼選 ORCA（盧盈良） | 誰來做、在哪裡做 | BOT（有身分、有記憶）對應 Muse 這邊；專案（repo／設定）對應 MaiAgent ETF IPO Demo。兩邊不要混：記憶與身分跟著 BOT，程式與設定跟著專案 |
| 專案規則檔三層拆檔（@chouhsinyo） | 規則放哪裡才不會被漏看 | 常駐紅線留主檔（30 行內）、SOP 拆技能按需載入、唯讀審查移子代理 |
| 多代理協同 3 個有效模式（@chouhsinyo） | 什麼時候才值得開多隻代理 | 只在需要互相推翻（競爭假設）或分工審查（三視角）時；改同一支檔走單代理 |

## 套到 MaiAgent ETF IPO Demo：一頁就夠

### 第一層：常駐紅線（主檔，永遠載入）
- 展示 only：不串行內 API、不真的申購／付款／簽署／取消，結果一律標 DEMO。
- 客戶隔離：同一個 webChatId 共用沒問題，隔離靠每位客戶不同的 sourceId／contactId；共用 sourceId 就會串話串憑證。
- 草稿狀態以後端為準（customer identity + draftId），每次 tool call 重新驗證 ownership。

### 第二層：SOP 技能（用到才載入）
- 知識庫匯入、卡片／表單調整、Mock MCP Server 啟動與驗收步驟這類多步驟流程。
- 會動到正式環境的動作標 `disable-model-invocation: true`，只准手動觸發。

### 第三層：唯讀三視角審查（子代理，工具鎖唯讀）
1. 安全／合規視角：sourceId 簽章、contact 憑證、signOut 後是否殘留 contextData。
2. 流程／狀態視角：draft 狀態機、卡片與後端狀態是否一致。
3. 測試視角：雙帳號隔離實測（A 建草稿、B 查不到、不串話）是品質門檻，沒過退回。

## 一句話
ORCA 分「誰／哪裡」，三層拆檔分「規則放哪」，多代理模式分「何時開多隻」。Demo 缺的不是更多代理，而是把紅線壓到一頁、把審查拆成三個唯讀視角。

## 說明
本頁為 Muse 合看整理，觀點來自三篇原文的對照與套用；原文著作權屬各原作者（盧盈良、Taiwan 🇹🇼 A Country @chouhsinyo），請連回原文與各精讀頁閱讀完整內容。
