---
title: "解決 ftp_put() cannot open that file 錯誤"
description: "用 FTP 上傳 WordPress 外掛時出現 ftp_put() can't open that file 錯誤？原因是 000webhost 的 Inode 使用量達到 100%，刪除不用的外掛與佈景主題即可解決。"
categories:
  - Website
tags:
  - WordPress
  - Website
  - FTP
  - 000webhost
abbrlink: f29c18d3
date: 2021-10-28 15:08:04
updated: 2026-12-01 17:53:45
---
<!--more-->
> **更新說明（2026 年 12 月）**：本文的情境發生在 000webhost，這個免費主機服務已經停止（實際狀況請以官方公告為準）。不過錯誤原因是主機的 Inode（檔案數量）配額用完，其他有 Inode 限制的虛擬主機也可能出現同樣的錯誤，處理方式相同：刪除不用的外掛、佈景主題和檔案。

這篇介紹How To Solve Ftp_Put() CanNot Open That File NoSuch File Or Directory。

### Reason & Solution
```sh
Reason:用FTP上傳目錄至WordPress的Plugin，上傳到一半會出現Ftp_put(): Can’t Open That File: No Such File Or Directory.

原因是000webhost的Dashboard中的Inode Usage Quota用到100%.

解決方法:刪除用不到的Plugin、佈景主題以及文章…來降低數量
```
