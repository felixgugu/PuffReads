---
template: doc
lang: zh-Hant
title: 土豆姐省 token 七層清單：越 deterministic 越省
subtitle: DavidKo Learning Journey 整理 Lauren Tan 的做法，前六層都不靠 AI 判斷，附好懂的落地作法。
file: deterministic-seven-layers
原作者: DavidKo Learning Journey
建頁日期: 2026-12-23
---
每次有人分享 Lauren Tan（@poteto，土豆姐）的 AI Coding 做法，留言總有一句「那是她有無限 token」。這篇說，她反覆講的是另一件事：越 deterministic，越省 token。

## 出處與作者
```kv cols=2
原作者: DavidKo Learning Journey
出處: [Facebook 原文](https://www.facebook.com/DavidLearningJourney/posts/pfbid04wABzH2N6LGjDXwaXfeSDvf6kz6nVdj9AeE4UkyBsj2qqPwaQ6ai4BEipvqTZ3Kpl)
原文日期: 2026-12-22
建頁日期: 2026-12-23
* 背景: Lauren Tan 所在 Grok Bot 團隊自述一個月合併約 11,000 個 PR，revert rate 約 0.5%。圖片來源見原文連結。
```

## 一句話結論
Linter、compiler、CI 測試是程式碼替你檢查，寫好後每跑一次都不用再付 token。叫 agent 互相 review，才是真的在燒。

## 七層清單，前六層不靠 AI 判斷
| 層 | 內容 | 管什麼 |
| --- | --- | --- |
| 1 Codebase 形狀 | 型別讓非法狀態寫不出來、deep module、AST codemod、刪 dead code | 讓錯誤根本寫不出來 |
| 2 靜態分析 | type check、自訂 lint rule、import 邊界、依賴規則 | 還沒跑就抓到問題 |
| 3 測試 | 整合與 E2E 優先、property-based、fuzzing、mutation、contract、differential | 檢查行為對不對 |
| 4 形式化方法 | TLA+、Lean、Z3、design by contract | 證明行為正確 |
| 5 Runtime | assertion、invariant、deterministic simulation、record and replay、canary | 看實際發生什麼 |
| 6 回饋迴路 | CI gate、hermetic build、sandbox、快速測試迴圈 | 讓上面六層能被 agent 用 |
| 7 Agent 判斷 | rules、skills、prompt、code review | 只留給工具決定不了的事 |

## 她實際怎麼用
- product code 禁用 useEffect，直接寫成 lint rule。
- 禁掉約 99% 註解，因為 agent 會拿註解替自己抄捷徑找理由。
- Electron 的 renderer 與 main 不准互相 import，由 dependency graph 分析加 lint 擋下。
- 包一支 CLI 讓 agent 自己點畫面、截圖存證，人看證據不看 diff。
- 用 TLA+ 檢查多裝置通知流程，用 Lean 證明自製 virtualization library 不會閃爍。

## 核心原則
每次糾正 agent，先問能不能變成一個可以重跑的檢查。寫不成，才加進 AGENTS.md。多數人剛好相反：AGENTS.md 越寫越長，檢查一條都沒多。

## 好懂的作法：從你手邊開始
不用一次學完七層。順序是先把「重複糾正」變成檢查，再慢慢往上加。

### 第一步：列出你糾正過 agent 的事
- 把最近一週你打過的糾正句話寫下來，例如「不要用這個 API」「這層不能 import 那層」「改完要跑測試」。
- 每條問一句：這能不能寫成一個指令，跑完就知道對錯？
- 能的，往下做成檢查；不能的，才留進 AGENTS.md，而且寫短。

### 第二步：由便宜的層開始，一次一條
| 你常糾正的事 | 變成檢查的作法 | 層 |
| --- | --- | --- |
| 不要用某個 API 或寫法 | 加一條 lint rule 禁用，訊息寫明改用什麼 | 2 |
| 模組之間不能亂 import | 加 import 邊界或依賴規則檢查 | 2 |
| 改完要確認沒壞 | 把關鍵流程寫成整合測試，CI 必跑 | 3、6 |
| 同一個 bug 修了又回來 | 先寫一個會失敗的測試重現它，再修 | 3 |
| 邊界值常常出錯 | 用 property-based testing 產生大量輸入驗證 | 3 |
| 狀態流程會卡死或重複 | 先畫狀態表，重要流程再考慮 TLA+ | 4 |
| 上線後才發現壞 | 加 assertion、log 與 canary，小流量先跑 | 5 |
| agent 說做完了但沒證據 | 要求附測試輸出或截圖，沒證據不算完成 | 6、7 |

### 第三步：一週只做三件事
- 挑最常糾正的一條，寫成 lint rule 或測試，進 CI。
- 把 AGENTS.md 裡已被檢查取代的規則刪掉，文件只留判斷類的東西。
- 下次糾正 agent 前，先停三秒問：這條能不能變成檢查？

### 怎麼知道有沒有用
- 同一類錯誤不再出現第二次，就是檢查在工作。
- 你打的糾正句話變少，token 花在做事而不是來回確認。
- AGENTS.md 變短，CI 檢查變多，方向就對了。

## 提醒
- 第 2 到第 5 層全是軟體測試與驗證幾十年的老東西，AI 沒發明它們，只是讓「不會」的代價顯示在 token 帳單上。
- 形式化方法（第 4 層）成本最高，只用在真的不能錯的流程，不要一開始就跳進去。

## 資源連結
- [Facebook 原文（DavidKo Learning Journey）](https://www.facebook.com/DavidLearningJourney/posts/pfbid04wABzH2N6LGjDXwaXfeSDvf6kz6nVdj9AeE4UkyBsj2qqPwaQ6ai4BEipvqTZ3Kpl)
- [圖片來源文章](https://xiaohu.ai/en/article/lauren-tan-all-code-is-slop/)

本頁為摘要整理，著作權屬原作者；「好懂的作法」為本頁補充。完整內容請回 [Facebook 原文](https://www.facebook.com/DavidLearningJourney/posts/pfbid04wABzH2N6LGjDXwaXfeSDvf6kz6nVdj9AeE4UkyBsj2qqPwaQ6ai4BEipvqTZ3Kpl) 閱讀。
