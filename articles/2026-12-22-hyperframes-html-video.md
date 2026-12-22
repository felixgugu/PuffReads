---
template: doc
lang: zh-Hant
title: HyperFrames：寫 HTML 就能做產品影片，HeyGen 開源 11 萬星
subtitle: mrpotatotech 介紹 HeyGen 的 HyperFrames：HTML、CSS 加可 seek 動畫逐格擷取，再用 FFmpeg 拼成 MP4，改標題或顏色就是改一行字重新 render。
file: hyperframes-html-video
原作者: mrpotatotech（@mrpotatotech）
建頁日期: 2026-12-22
---
做產品發佈影片不用再開剪輯軟體，寫 HTML 就好。這是 mrpotatotech 對 HeyGen 開源專案 HyperFrames 的一句話定位；本頁整理原文重點，並對照 GitHub repo 的 README 查證星數、授權與用法。

## 出處與作者
```kv cols=2
原作者: mrpotatotech（@mrpotatotech）
出處: [Threads 原文](https://www.threads.com/@mrpotatotech/post/DhPREh3jhjF)
原文日期: 2026-12-21
建頁日期: 2026-12-22
* 專案: [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)，Apache-2.0；原文稱累積 111,637 星，本頁 2026-12-22 查證為 111,708 星、10,489 forks，repo 建立於 2026-03-10。
```

## 一句話結論
HyperFrames 把影片定義成 HTML 檔案。用 data attributes 標時間與軌道，動畫用可 seek（可跳到任意影格）的方式寫。Render 時逐格擷取，再用 FFmpeg 編碼成 MP4。同樣輸入永遠產出同樣影片。改版就是改文字、改顏色、重新 render。對 launch video 和社群短片這種要反覆改的內容特別順。

## 怎麼運作
```flow
寫 HTML 組合 -> 瀏覽器即時預覽 -> headless Chrome 逐格 seek 擷取 -> FFmpeg 編碼 -> MP4
```
- 組合（composition）就是一個 HTML 檔：`data-start`、`data-duration`、`data-track-index` 標出每個片段的時間與軌道。
- 動畫可用 GSAP、CSS、Lottie、Three.js、Anime.js、WAAPI，或自寫 frame adapter，前提是可 seek、影格精確。
- 不需要 React，也沒有專有時間軸格式；`index.html` 本身就能在瀏覽器預覽，沒有 build step。
- 確定性（deterministic）是賣點：同輸入、同影格、同輸出，適合 CI、迴歸測試與自動化 render。

## 四種用法
| 入口 | 適合誰 | 怎麼開始 |
| --- | --- | --- |
| HyperFrames Studio（瀏覽器） | 不寫程式的人；描述影片或丟入自己的素材，內建 agent 製作與剪輯 | 免費 HeyGen 帳號登入 |
| HyperFrames Studio app | 桌面剪輯；打字或點選修改，可用內建 agent 或自己的 Claude Code / Codex | 下載 Mac / Windows / Linux 版，有免費方案 |
| Coding agent 或 CLI | Claude Code、Codex、Cursor、Gemini CLI 等 agent，或手動下 CLI | `npx skills add heygen-com/hyperframes` 裝 skills |
| Claude / ChatGPT / Grok（beta） | 在聊天裡做影片、免安裝；ChatGPT 限 Business、Enterprise、Edu 工作區 | 連接 HyperFrames by HeyGen |

## 給 coding agent 的 skills
repo 附 10 個 skills，教 agent 完整的影片製作迴圈：規劃、寫合法 HTML、接可 seek 動畫、加素材、lint、預覽、render。核心組（core set）6 個：
- `/hyperframes`：所有做影片請求先讀它，含 render 合約與工作迴圈。
- `/hyperframes-cli`：CLI 操作（scaffold、檢查、預覽、本機/雲端 render、分享）。
- `/hyperframes-registry`：約 450 個現成 blocks 與 components（轉場、字幕、圖表、地圖、3D 等），以可編輯原始碼安裝。
- `/media-use`：取得或生成音樂、音效、圖片、配音、字幕等素材。
- `/reverse-any-video`：把任何影片重建成可編輯的 HyperFrames 專案，逐格對照原片。
- `/style-sampling`：用五種已驗證風格做新一集解說影片。

按需安裝的還有 `/figma`、`/slideshow`、`/remotion-to-hyperframes`、`/agent-wrapped`。原文的說法是「描述想要的影片它就自己排」，指的就是這組 skills。

## 和 Remotion 的差別
兩者都用 headless Chrome 加 FFmpeg render，差在寫作模型：Remotion 押 React components，HyperFrames 押人和 agent 都好寫的純 HTML。
| 面向 | HyperFrames | Remotion |
| --- | --- | --- |
| 寫作方式 | HTML + CSS + 可 seek 動畫 | React components |
| Build step | 無，`index.html` 直接播放 | 需要 bundler |
| 交給 agent | 純 HTML 檔 | JSX / React 專案 |
| 分散式 render | 本機與 AWS Lambda | Remotion Lambda，較成熟 |
| 授權 | Apache 2.0 | source-available 的 Remotion License |

## 能做什麼
- 產品 demo、教學、launch video：從官網或螢幕錄影出發。
- 社群短片：動態字幕、疊加圖卡、音樂。
- 資料視覺化、圖表競速、地圖動畫；PR walkthrough 與 changelog 影片。
- 用程式做 motion graphics 取代 After Effects，嵌進自動化內容管線。
- 自己的手機素材剪成 TikTok / Instagram 品牌短片、video podcast 多機位剪輯（Studio app）。

## 注意事項
- 開源的是 framework 本體（Apache-2.0、無 per-render 費用）；Studio 有免費方案與付費 Pro（README 標示每月 25 美元），新帳號有一次性 credits，額度與價格以官網為準。
- 本機 CLI 需要 Node.js 22.19+ 與 FFmpeg；也可雲端 render 或自架 AWS Lambda。
- 星數是 2026-12-22 查證值，會隨時間變動；原文的 111,637 與查證值接近，數字可信。
- 本頁未實際安裝或 render 測試，效果描述來自原文與 README。

## 資源連結
- GitHub repo：https://github.com/heygen-com/hyperframes
- 文件與 Quickstart：https://hyperframes.heygen.com
- Studio（瀏覽器版）：https://hyperframes.studio
- Catalog（現成 blocks）：https://hyperframes.heygen.com/catalog

## 版權註記
本頁為精讀整理，原文著作權屬 mrpotatotech（@mrpotatotech），專案資訊來自 HeyGen 的開源 repo（Apache-2.0）。原文連結：https://www.threads.com/@mrpotatotech/post/DhPREh3jhjF
