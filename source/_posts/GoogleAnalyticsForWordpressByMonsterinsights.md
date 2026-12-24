---
title: "WordPress 用 MonsterInsights 串接 GA"
description: "WordPress 安裝 MonsterInsights 外掛串接 Google Analytics 的步驟：建立 GA 帳號與通用 Analytics 資源，再從外掛設定連結網站完成追蹤。"
categories:
  - Website
tags:
  - WordPress
  - Website
  - GoogleAnalytics
  - MonsterInsights
abbrlink: ca5b9589
date: 2021-10-27 10:21:32
updated: 2026-12-01 17:53:45
---
<!--more-->
> **更新說明（2026 年 12 月）**：本文第 3、4 步建立的「通用 Analytics」資源，Google 已於 2023 年 7 月停止處理資料，現在建立資源只能使用 GA4。MonsterInsights 外掛的安裝步驟仍可參考，但請改為建立 GA4 資源；也可以參考 [WordPress 用 Site Kit 串接 AdSense 教學](/posts/e0aa58e3/)，用 Google 官方的 Site Kit 外掛一次串接 Analytics 與 AdSense。

這篇介紹GOOGLE ANALYTICS FOR WORDPRESS BY MONSTERINSIGHTS。

### Step by step
```sh
1.WordPress後台 -> 外掛 -> 搜尋並安裝Google Analytics for WordPress by MonsterInsights

2.建立Google Analytics帳號

3.在Google Analytics管理 -> 建立資源 -> 顯示進階選項 -> 點選<建立通用 Analytics (分析) 資源>

4.填入網站網址 -> 點選只建立通用 Analytics (分析) 資源

5.在WordPress後台 -> 外掛 -> Google Analytics for WordPress by MonsterInsights -> Settings -> Connect MonsterInsights -> 完成設定
```