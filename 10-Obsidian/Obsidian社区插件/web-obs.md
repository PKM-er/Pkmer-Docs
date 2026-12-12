---
uid: 1796981895406000
title: "Obsidian 插件：Web-Obs Site Globe"
tags: ["图表与可视化", "第三方工具集成", "文件管理", "obsidian插件"]
description: "把网页一键抓进仓库，变成干净的 Markdown 笔记，还能在交互式 3D 站点球体上探索它的结构。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Web-Obs Site Globe

> [!Note] 插件名片
> - 插件名称：Web-Obs Site Globe
> - 插件作者：Agrici Daniel
> - 插件说明：把网页一键抓进仓库，变成干净的 Markdown 笔记，还能在交互式 3D 站点球体上探索它的结构。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '第三方工具集成', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/agricidaniel/web-obs)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?web-obs)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/agricidaniel/web-obs/master/README.md)



## 概述

Web-Obs Site Globe 将任意网站转化为 Obsidian 库中的纯净 Markdown 笔记，并生成可交互的 3D 站点地图。它自动抓取公开页面，本地保存图片以确保离线可用，同时通过 Globe、Road 和 Clusters 三种视图直观展示页面层级与链接关系，让你一眼看清网站结构。

典型场景包括个人知识库构建与网站健康自检。例如，你可以将参考文档站整体导入笔记库，方便后续检索与离线阅读；或者在发布新站点前，利用其健康检查卡片快速评估可爬取性、安全性及速度，并发现死链或配置缺失问题，无需额外工具即可定位技术短板。

相比普通网页剪藏插件，Web-Obs 的核心优势在于“诊断”与“任务管理”。它不仅抓取内容，还生成包含重复页面、结构化数据缺失等问题的审计报告，并将每项发现自动转化为 `_tasks.md` 中的待办事项。任务状态会随后续抓取自动更新，若问题修复则任务自动关闭，实现了从“发现问题”到“跟踪解决”的闭环，且全程本地运行，无需账号或 API 密钥。

使用前需注意，该插件仅限桌面端使用，且要求电脑预装 Python 3.14 或更高版本，需手动配置环境。它不适合移动端用户，也不适合需要实时 Core Web Vitals 现场数据或完整 SEO 评分的场景，其浏览器计时仅为本地实验室数据。此外，请确保仅抓取你有权访问的网站，并尊重目标站点的服务条款。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


