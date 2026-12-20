---
template: doc
lang: zh-Hant
title: 別再叫 AI「幫我寫測試」：Claude Code × Playwright 指南
subtitle: 敏捷三叔公分享的六個重點，背後是一篇完整的英文實作指南：先訂規範，再驗收。
file: claude-code-playwright-tests
原作者: 敏捷三叔公（@kojenchieh）
建頁日期: 2026-12-20
---
AI 產生的自動化測試不穩定，往往不是 AI 不會寫，而是團隊缺乏明確規範與驗收機制。敏捷三叔公在 Threads 下了這個結論。他附上原文連結，是一篇完整的 Claude Code × Playwright 實作指南。本頁整理兩者的重點。

## 出處與作者
```kv cols=2
原作者: 敏捷三叔公（@kojenchieh）
出處: [Threads 原文](https://www.threads.com/@kojenchieh/post/DhJreHkEsJJ)
原文日期: 2026-12-19
建頁日期: 2026-12-20
* 延伸原文: [Claude Code and Playwright: E2E Tests That Last](https://codetycoon.dev/blog/claude-code-playwright-tests)（Anton Goldshtein，2026-12-13 修訂）。本頁同時整理該文重點。
```

## 一句話結論
AI 負責探索與撰寫，Playwright 負責執行；先把規範寫下來，再確實驗收，測試才值得信任。

## 六個重點（Threads 版）
1. AI 負責探索與撰寫，Playwright 負責執行。
2. 提供種子測試，先審查測試計畫。
3. 在 CLAUDE.md 定義測試規範。
4. 重複執行五次，檢查穩定性與修復品質。
5. CI 不依賴 AI 模型，確保結果可預期。
6. 從單一流程開始，逐步擴大測試範圍。

## 原文指南的作法
### 兩條路線：MCP 或 Test Agents
- **Playwright MCP**：通用瀏覽器伺服器，用無障礙快照讓 AI 操作網頁；開啟 testing 能力後，有產生 locator 與驗證元素的工具。
- **Playwright Test Agents**：內建於 Playwright Test，三個角色分工。Planner 探索並產出 Markdown 測試計畫，Generator 把計畫變成測試檔，Healer 執行並自動修復失敗測試。
- 建議：新建測試套件用 Test Agents，計畫是可審查的 Markdown；只想戳單一頁面或重現 bug，用 MCP。

### 種子測試與計畫先行
- 先寫 seed test 做完登入、建資料、進儀表板等無聊設定，讓 Agent 每次探索都從使用者起點開始。
- 不要讓 Agent 每次自己找登入表單，浪費 token 又產出每個測試都走 UI 登入的寫法。
- 計畫先給人看：讀英文計畫是最便宜的審查點，缺情境或預期錯誤一眼可見。
- Generator 寫測試時會即時驗證 selector 與 assertion，這是它勝過「憑記憶寫測試」的地方。

### 把規範寫進 CLAUDE.md
- Locator 順序：getByRole、getByLabel、getByText、getByTestId；不用 CSS class、XPath 與 nth()。
- Assertion 用 web-first 寫法，會自動等待重試；不用先取值再判斷的一次性檢查。
- 禁止固定 sleep；要等就等回應、網址或元素狀態。
- 每個測試自建資料、不依賴其他測試；第三方服務用 page.route 模擬。
- 宣稱完成前先跑測試並回報結果。跑過三次通過，比「寫好了」有意義得多。

### 撐得過改版的 selector
- 測使用者看得到的行為，不測 class 名稱。Role locator 最接近使用者與輔助科技的感知方式。
- Agent 找不到 getByRole 時常退回 CSS 路徑。這是訊號：螢幕閱讀器使用者也找不到，該修的是 App 的標籤與語意。
- 沒有穩定 role 或文字的元素，用 data-testid 作為明確契約，但排在後面用。

### 等待與斷言：flaky 的兩大來源
- Playwright 本來就會自動等待元素可見、穩定、可點擊。固定 sleep 只拖慢通過的測試，救不了失敗的。
- 不要用 force 點擊繞過遮擋，那通常是真 bug 或該關掉的 cookie 橫幅。
- 檢查 Agent 產出可用兩個搜尋：`expect(await` 與 `waitForTimeout` 都應該查無結果。

### 隔離與 fixture
- 每個測試完全隔離：自己的 storage、資料與 cookie。Agent 常寫出「第二個測試依賴第一個填好的購物車」，平行跑就爆。
- 設定放進 fixture，每個測試拿到全新頁面與自建資料；資料用 API 建、加唯一後綴避免平行衝撞。
- 不測自己不控制的第三方，模擬或封鎖它們。

### 執行、trace 與 healer 的風險
- 新測試先單獨重跑五次，連過五次是便宜的穩定性檢查。
- 失敗看 trace viewer，不要只看截圖；trace 有時間軸、每步 DOM 快照與網路請求。
- Healer 能修 selector，也可能把 assertion 放寬或直接跳過測試。每次修復都要像審人的變更一樣看 diff。
- 一個被悄悄掏空的測試，比紅燈的測試更糟。

### CI 裡不要放模型
- 產出的測試是普通 Playwright 檔案，CI 直接跑，結果確定、免費、不需 API 金鑰。
- CI 建議 workers 設 1 保穩定，並設全域逾時，避免卡死的套件吃掉報告。
- 要讓 AI 在 CI 分流失敗或提修復 PR，另開一個顧問性質的 job。放行與否的閘門不要交給模型決定。

## 常見錯誤清單
- 測試共享狀態：順序跑會過，平行跑就失敗。
- 斷言行銷文案：文案一改就紅。改斷言狀態、數量、網址、role。
- 斷言「請求有發出」而非「確認畫面有出現」。優先測使用者看到的結果。
- getByText 範圍太寬：會匹配子字串與隱藏文字。用 role 加名稱或先縮小範圍。
- 第三方未模擬：分析工具、聊天外掛、支付沙箱掛掉就拖垮套件。
- 探索權限太大：對共享 staging 有寫入權的 Agent 能製造大量資料。用最小權限與拋棄式環境。

## 資源連結
- [Threads 原文（敏捷三叔公）](https://www.threads.com/@kojenchieh/post/DhJreHkEsJJ)
- [延伸原文：Claude Code and Playwright 指南](https://codetycoon.dev/blog/claude-code-playwright-tests)
- [課程：GenAI 時代下的敏捷測試（2027/01/17）](https://agile3uncles.com/products/t005/)

本頁為摘要整理，著作權屬原作者；完整內容請回 [Threads 原文](https://www.threads.com/@kojenchieh/post/DhJreHkEsJJ) 與延伸原文閱讀。
