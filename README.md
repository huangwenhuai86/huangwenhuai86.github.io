# 博客使用说明

- 站点：https://huangwenhuai86.github.io/
- 源码：https://github.com/huangwenhuai86/huangwenhuai86.github.io
- RSS：https://huangwenhuai86.github.io/feed.xml

## 写新文章

在 `_posts/` 目录新建 `YYYY-MM-DD-标题.md`，内容：

```
---
layout: post
title: 文章标题
date: 2026-12-12 09:00:00 +0800
categories: 随笔
---

正文。
```

推送后约 1 分钟自动发布，首页自动列出。分类名建议保持英文或简短中文，避免路径过长。

## 改主题 / 配置

编辑根目录 `_config.yml`。当前使用 GitHub Pages 默认主题 + jekyll-feed（RSS）。

## 绑定自定义域名

1. 仓库根目录建 `CNAME` 文件，一行写域名（不带 `https://`）
2. 域名解析添加 `CNAME` 记录指向 `huangwenhuai86.github.io`
3. 若用 apex 域（如 `example.com`），改用 `A` 记录指向 `185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`
