---
template: doc
lang: zh-Hant
title: 十顆咖啡豆看懂 AI 實驗室的取捨
subtitle: 人蔘 Try Catch 談 Astra 6.3、共用額度與 Skydive：資源有限，先停哪條線？
file: astra-6-3-coffee-beans
原作者: 人蔘 Try Catch（YouTube）
建頁日期: 2026-12-20
---
ChatGPT 與 Codex 共用額度後，使用者開始計較用量。作者用十顆咖啡豆比喻實驗室資源，問：今晚少了兩顆，你先停哪條線？

## 出處與作者
```kv cols=2
頻道: 人蔘 Try Catch
出處: [YouTube 原影片](https://www.youtube.com/watch?v=k1kyDhPsekQ)
發布日期: 2026-12-18
片長: 8 分 21 秒
建頁日期: 2026-12-20
* 字幕: 繁體中文人工字幕。本頁依章節整理，時間戳可跳回原影片對應段落；內容為作者主張，未逐項查證產品宣稱。
```

## 一句話結論
資源不夠時，先消除「失敗重跑」的浪費，不要先砍新產品探索，也不要讓今晚的使用者排隊挨罵。

## 分段重點
### [00:00 從罵翻到狂歡](https://www.youtube.com/watch?v=k1kyDhPsekQ&t=0s)
- Reddit 風向從抱怨工作失效，轉為讚嘆 Astra 6.3。
- 質疑仍在：月付 200 美元為何額度要共用？實驗室為何還有空做 Skydive？

### [00:30 兩筆額度怎麼算](https://www.youtube.com/watch?v=k1kyDhPsekQ&t=30s)
- ChatGPT 高階推理與 Codex 改共用額度，即使宣稱可用量三倍，使用者仍要算早上討論會不會擠壓下午寫程式。

### [01:05 十顆豆子的實驗室](https://www.youtube.com/watch?v=k1kyDhPsekQ&t=65s)
- 五顆服務今晚使用者、三顆訓練下一代模型、兩顆開發新產品。
- 每天挪用新產品的豆子救急，半年後新產品只剩簡報；讓使用者排隊則傷信任。
- 先查數據：多少用量是第一次做錯、被迫重跑的浪費？

### [01:51 一百件工作的成本](https://www.youtube.com/watch?v=k1kyDhPsekQ&t=111s)
- 舊模型：一百件每件 1 元，四十件失敗重跑，總成本 140 元。
- 新模型：單次 1.2 元，但只失敗十件，總成本 132 元，反而省 8 元。
- 應比較「成功交付一件」的總成本，也要算使用者盯著修正的時間。

### [02:28 同一張架構圖，兩種拍法](https://www.youtube.com/watch?v=k1kyDhPsekQ&t=148s)
- 舊版像簡報：小黃點沿線移動、逐格亮起。新版讓鏡頭跟著工單走進架構，最後拉遠看全貌。
- 舊版像簡報，是因為框架先寫死了版面與動畫，模型只能在形式內產出。

### [03:27 模型換代，哪些程式該拆](https://www.youtube.com/watch?v=k1kyDhPsekQ&t=207s)
- Harness 是模型周邊的輔助機制：找檔案、檢查結果、補上的限制規則。
- 模型變強後，部分舊輔助該拆（拿掉版面限制，鏡頭立刻變好）；但字幕對齊檢查仍要留。
- 風險：拆掉教會模型的工作方法，一次完成可能變重跑三次。

### [04:44 同一家實驗室，兩種速度](https://www.youtube.com/watch?v=k1kyDhPsekQ&t=284s)
- 互動操作要即時回應；整支影片檢查可以等吃完飯再看。
- 不同時間要求的任務，不該用同一種速度與成本配置。

### [05:16 Skydive 到底想看什麼](https://www.youtube.com/watch?v=k1kyDhPsekQ&t=316s)
- Skydive 讓助理看 Mac 畫面、指引或直接操作，可中途打斷改方向。
- 作者認為最有價值的不是螢幕內容，而是觀察使用者如何用助理完成工作。

### [05:42 Duet 用 Python 做動態設計](https://www.youtube.com/watch?v=k1kyDhPsekQ&t=342s)
- Duet 不用既有影片框架，直接寫 Python 逐格算畫面；改直式時重新排版，不只裁切。
- 「寫程式能力延伸到動態設計」本身就是給模型團隊的方向訊號。

### [06:20 從範式到模型原生能力](https://www.youtube.com/watch?v=k1kyDhPsekQ&t=380s)
- 用不同店家、圖片反覆做橫直式影片並修正問題，形成可重複的範式。
- 好案例拿去訓練、未曝光案例留作測驗；換新題目不給規則也能做，才是模型原生能力。

### [07:06 工作方法怎麼傳出去](https://www.youtube.com/watch?v=k1kyDhPsekQ&t=426s)
- 官方稱 Skydive 影音不保留、不用於訓練；公開影片本身就是傳播工作方法的方式。
- 作者願意投入探索的那兩顆豆子，提早半年知道下一代模型該學什麼。

### [07:43 今晚缺的兩顆怎麼辦](https://www.youtube.com/watch?v=k1kyDhPsekQ&t=463s)
- 功能突然不能用會嚴重傷害信任；連續被影響三次，使用者可能不再回來。
- 結論：不犧牲今晚使用者的五顆，先消除失敗重跑的浪費。

## 資源連結
- [YouTube 原影片](https://www.youtube.com/watch?v=k1kyDhPsekQ)
- [ChatGPT 與 Codex 共用額度（OpenAI 說明）](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits)
- [Astra 6.3 用量與工具（OpenAI 說明）](https://help.openai.com/en/articles/20001275-agentic-tools-in-chatgpt)
- [Skydive 的使用與資料設定（OpenAI 說明）](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac)
- [You should rewrite that code（X 貼文）](https://x.com/poteto/status/2133772718067925321)

## 版權說明
```callout info 摘要整理
本頁為摘要整理，影片著作權屬頻道「人蔘 Try Catch」。完整內容請回 [YouTube 原影片](https://www.youtube.com/watch?v=k1kyDhPsekQ) 觀看。
```
