---
title: "VLC 場景過濾器 Recording Ratio 設定教學"
description: "VLC 場景視訊過濾器的 Recording Ratio 怎麼設定？它代表每隔幾格截一次圖，例如 30fps 影片設 300 就是每 10 秒截一張，並教你查詢影片的 fps。"
categories:
  - Software
tags:
  - VLC Media Player
  - Scene Filter
  - Recording Ratio
abbrlink: e72128d8
date: 2024-02-26 17:59:09
updated: 2026-12-02 08:58:49
---
<!--more-->
How To Set VLC Player Scene Filter Recording Ratio

Process:
-----------------------------------------------------------------------------------------------
Define Recording Ratio:
Recording ratio is the frame interval after which an automatic screenshot is taken.
For a 30 frame per second (fps) video, entering 300 as Recording ratio would take a screenshot every 10 seconds and 1500 would make it 50 seconds.
To find out the fps of a movie, open a video and go to Tools > Codec information [Ctrl + J].

對於30fps影片來說，設定300會每10秒截圖一次。設定1500則每50秒截圖一次。

## 補充說明

### Recording Ratio 怎麼算？

Recording Ratio 的意思是「每隔幾個畫格截一張圖」，所以：

**Recording Ratio = 影片 fps × 想要間隔的秒數**

| 影片 fps | 每 1 秒一張 | 每 10 秒一張 | 每 60 秒一張 |
|---|---|---|---|
| 24 fps | 24 | 240 | 1440 |
| 30 fps | 30 | 300 | 1800 |
| 60 fps | 60 | 600 | 3600 |

影片的 fps 可以在 VLC 播放時，從「工具 > 編解碼器資訊」（Ctrl + J）查看。

### 啟用場景過濾器的步驟

1. 開啟 VLC，點選「工具 > 偏好設定」。
2. 左下角「顯示設定」選擇「全部」。
3. 左側展開「視訊 > 濾鏡」，點選「場景濾鏡」：設定圖片格式（例如 png）、存放目錄路徑，以及 Recording Ratio。
4. 回到左側「視訊 > 濾鏡」，在右側勾選「場景視訊濾鏡」，按下儲存。
5. 重新開啟 VLC 並播放影片，就會依設定的間隔自動截圖到指定資料夾。

### 注意事項

- 場景過濾器啟用後，之後播放的**每一部影片**都會自動截圖，用完記得回到設定取消勾選，以免資料夾被大量圖片塞滿。
- 如果只是想截一張畫面，不需要開場景過濾器，播放時直接使用 VLC 的快照功能即可（Windows 預設快捷鍵為 Shift + S）。

延伸閱讀：[用 VLC 從 MP4 影片擷取 PNG 截圖](/posts/941e3846/)
