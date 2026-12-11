# 博客使用说明

站点地址：https://huangwenhuai86.github.io/

## 写新文章

1. 在 `_posts/` 目录新建文件，命名格式：`YYYY-MM-DD-标题.md`
2. 文件开头写元信息：

```
---
layout: post
title: 文章标题
date: 2026-12-12 09:00:00 +0800
categories: 分类名
---

正文从这里开始。
```

3. 提交推送后，1–2 分钟自动发布。

## 本地预览（可选）

需要 Ruby + Bundler 环境；不装也能直接在线写。

## 自定义域名

拿到域名后，在仓库根目录建 `CNAME` 文件，内容为域名（一行，不带 `https://`），再到域名解析处添加 `CNAME` 记录指向 `huangwenhuai86.github.io`。
