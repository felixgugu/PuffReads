---
template: doc
lang: zh-Hant
title: NemesIIS Autohunt 蠕蟲鎖定 IIS，臺灣在優先名單
subtitle: ESET 揭露自我擴散蠕蟲利用 CVE-2026-142748，修補後還要重開機才生效
file: nemesiis-autohunt-worm
原作者: Adams Chen（Facebook 公開社團 ISMS資安管理系統主導稽核員聯誼會）
建頁日期: 2026-12-20
---
一隻會自己找目標的蠕蟲，正在掃全球對外開放的 IIS 伺服器。臺灣在它的優先攻擊名單裡。

## 出處與作者
```kv cols=2
分享者: Adams Chen（Facebook 公開社團「ISMS資安管理系統主導稽核員聯誼會」）
出處: [Facebook 原文](https://www.facebook.com/groups/133840003344129/permalink/29805573542410716/)
原文日期: 2026-12-19
建頁日期: 2026-12-20
* 查證: 貼文附的央廣連結指向另一篇新聞，與本事件不符。本頁改以 ESET 揭露與後續資安廠商報導交叉核對，數字均標明來源。
```

## 發生什麼事
- ESET 於 2026-12-14 揭露蠕蟲 NemesIIS Autohunt，微軟 12-15 確認其自我擴散行為。
- 它利用 CVE-2026-142748：ASP.NET（.NET Framework）程式碼注入漏洞，CVSS 9.8，未登入者一個請求即可在 IIS 程序內執行程式碼。
- 微軟 12-08 已釋出修補；CISA 12-09 列入已知被利用漏洞清單。
- Huntress 統計至 12-12 已有約 3,395 台伺服器、約 3,066 個組織受影響。

## 它怎麼擴散
1. 選國家：約 70% 從 34 個優先國家挑選，含臺灣、美國、中國、日本。其餘從另外 74 國挑選，合計 108 國。
2. 掃網段：下載該國 IP 範圍，隨機挑一個 /16 網段，用 512 執行緒掃 80 與 443 埠。
3. 辨識與利用：找出 IIS / ASP.NET 主機後，用漏洞植入下載工具，再取得後續攻擊程式。
4. 後續載荷不一：ESET 觀察到下載器與門羅幣挖礦；其他廠商在同一漏洞上看到勒索軟體與竊密工具，那是不同攻擊者共用同一漏洞。
- 蠕蟲的狀態訊息為簡體中文，ESET 研判作者為中文使用者；歸屬尚未定論。

## 防護清單
```callout err 修補後必須重開機
12-08 的 .NET Framework 更新要重開機才生效。Sophos 發現有客戶 12 台 IIS 中 7 台已修補但未重開，仍處於可被利用狀態。
```

1. 立即修補所有對外 IIS / ASP.NET 主機，含只有預設網站的主機，並重開機確認版本。
2. 清查是否已被植入：檢查 sihosts.exe、iis.exe 等異常檔案與排程工作。
3. 回溯 12-08 之後的 IIS、WAF 日誌，找異常請求與主機活動。
4. 強化監控與告警，關鍵系統優先隔離與盤點。
5. 修補只能擋新攻擊，不會清除既有感染；發現跡象要當入侵事件處理。

## 資源連結
- [Facebook 原文：Adams Chen 分享](https://www.facebook.com/groups/133840003344129/permalink/29805573542410716/)
- [CVE 紀錄：CVE-2026-142748](https://www.cve.org/CVERecord?id=CVE-2026-142748)
- [Brandefense：NemesIIS Autohunt 警報](https://brandefense.io/security-news/nemesiis-autohunt-iis-worm/)

## 版權說明
```callout info 摘要整理
本頁為摘要整理，貼文著作權屬分享者 Adams Chen，事件資訊來自 ESET 與各資安廠商公開報導。完整內容請回 [Facebook 原文](https://www.facebook.com/groups/133840003344129/permalink/29805573542410716/) 閱讀。
```
