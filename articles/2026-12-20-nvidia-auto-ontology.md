---
template: doc
lang: zh-Hant
title: NVIDIA Auto Ontology：先建商業本體，再讓 AI 查資料庫
subtitle: AI郵報介紹 NVIDIA 開源工具，用自動草擬加專家認證根治 Text-to-SQL 抓錯欄位
file: nvidia-auto-ontology
原作者: AI郵報（@aiposthub）
建頁日期: 2026-12-20
---
AI 查資料庫算錯營收，通常不是 SQL 語法錯，而是它不懂公司對「淨營收」「活躍客戶」的商業定義。Auto Ontology 先把定義建成一層商業本體，再讓代理透過 MCP 查。

## 出處與作者
```kv cols=2
原作者: AI郵報（@aiposthub）
出處: [Threads 原文](https://www.threads.com/@aiposthub/post/DhGyMd3Eqlj)
原文日期: 2026-12-18
建頁日期: 2026-12-20
完整解析: [AI郵報網站文章](https://www.aiposthub.com/nvidia-auto-ontology-open-source-text-to-sql-guide-20261218/)
* 查證: 本頁已核對官方 repo [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) 存在，授權 Apache-2.0，MCP 伺服器以 FastMCP 實作且為唯讀工具。星數為原文 2026-12-18 的說法，約 1.79 萬。
```

## 問題出在哪
- 欄位語意模糊：`amt_01`、`status_flag` 這類縮寫看不出含稅未稅，訂單、發票、出貨表的「金額」還各代表不同口徑。
- 隱性規則在人腦裡：哪些狀態碼是作廢單、哪些表該怎麼 JOIN，常只留在資深分析師的歷史查詢裡。
- 跨部門口徑不一致：行銷的「活躍用戶」和業務的「活躍客戶」定義不同，AI 每次隨機套用，報錯兩次管理層就棄用。

```callout warn 本質不是模型不夠聰明
Text-to-SQL 幻覺的本質，是模型與資料庫之間少了一層經過認證的商業語意地圖。把測試表、作廢訂單、含稅未稅欄位混在一起算，數字再精確也是錯的。
```

## 四階段管線
```flow LR
掃描資料庫 -> 草擬商業本體: 結構與歷史查詢
草擬商業本體 -> 專家認證: 人工審核
專家認證 -> MCP 唯讀服務: FastMCP
MCP 唯讀服務 -> AI 代理: 標準介面查詢
```

1. 掃描：連接 PostgreSQL、Snowflake、Databricks、BigQuery、ClickHouse、MySQL、DuckDB 等來源，讀結構、檢視表與歷史查詢紀錄。
2. 草擬：用 LLM 推斷外鍵關聯、實體分類與指標公式，編譯成圖狀語意草稿，存在 PostgreSQL 加 pgvector。
3. 認證：資料分析師或財務人員審核定義，核准後才成為代理可採信的單一事實來源。自動草稿不能直接上線。
4. 服務：以 FastMCP 唯讀工具提供查詢，代理不持有資料庫帳密。

## 三種方案差異
| 維度 | Prompt 加 DDL | 手寫語意層 | Auto Ontology |
|---|---|---|---|
| 建置 | 貼結構與範例 | 全手工定義模型 | 自動草擬，專家認證 |
| 指標一致性 | 低，易換口徑 | 高，維護靠人工 | 高，認證後統一查表 |
| 跨表關聯 | 不穩定 | 穩定，要手動維護 | 結合歷史 SQL 推斷 |
| 權限 | 代理常持有連線 | 依 BI 平台控管 | MCP 唯讀，隔離帳密 |
| 代理串接 | 每個 Agent 重寫 | 偏固定報表 | 原生 MCP、API、CLI |
| 授權 | 依框架而異 | 進階功能常綁商用 | Apache-2.0，可自架 |

## 台灣企業落地建議
- 從唯讀分析庫開始：先接資料倉儲或分析複本，不要第一天就接正式 ERP 交易庫。
- 先挑單一業務域試點：例如每週業績與客戶回購，或物料庫存週轉，跑通掃描、草擬、認證、MCP 查詢的最小閉環。
- 用真實錯題驗證：搭配評估工具庫 `auto-ontology-eval`，用常問錯的題目量化欄位誤用率改善。
- 導入前三項體檢：歷史查詢與註解是否乾淨、誰是業務口徑負責人、MCP 唯讀權限與使用者分群怎麼劃。
- 資料不出內網：模型可用 NVIDIA NIM 地端運行，或接自託管的 OpenAI 相容端點。

## 什麼情況不用導入
```callout info 先看規模
核心報表只有 5 到 10 張乾淨的表、命名清楚、沒有跨部門口徑爭議時，精簡文件加資料庫 View 就夠了。Auto Ontology 的價值在數十至上百張表、關聯複雜、多個代理要共用同一套口徑的環境。分析師也不會被取代，重心轉到定義認證與資料治理。
```

## 資源連結
- [Threads 原文：AI郵報](https://www.threads.com/@aiposthub/post/DhGyMd3Eqlj)
- [AI郵報完整解析](https://www.aiposthub.com/nvidia-auto-ontology-open-source-text-to-sql-guide-20261218/)
- [官方 repo：NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)
- [評估工具庫：NVIDIA/auto-ontology-eval](https://github.com/NVIDIA/auto-ontology-eval)

## 版權說明
```callout info 摘要整理
本頁為摘要整理，著作權屬原作者 AI郵報。完整內容請回 [Threads 原文](https://www.threads.com/@aiposthub/post/DhGyMd3Eqlj) 與其網站文章閱讀。
```
