---
uid: 1796981856490000
title: "Obsidian 插件：HTML Coursebook"
tags: ["搜索与排序", "文件管理", "学习与教育", "obsidian插件"]
description: "把本地 HTML 项目文件夹当成一个可交互的文档来用，支持全文搜索和实时刷新。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：HTML Coursebook

> [!Note] 插件名片
> - 插件名称：HTML Coursebook
> - 插件作者：gyula-coder
> - 插件说明：把本地 HTML 项目文件夹当成一个可交互的文档来用，支持全文搜索和实时刷新。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['搜索与排序', '文件管理', '学习与教育', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gyula-coder/obsidian-html-coursebook)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?html-coursebook)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gyula-coder/obsidian-html-coursebook/master/README.md)



## 概述

HTML Coursebook 将本地包含 index.html 的文件夹视为单一交互式文档，直接在 Obsidian 原生文件栏中呈现。它无需转换、打包或启动本地服务器，即可在独立的浏览器渲染器中运行 JavaScript、样式、视频及 Canvas 等交互内容，让生成的课程或报告保持目录结构完整的同时，像普通笔记一样被点击和阅读。

适合存放自动生成或交互式学习材料的用户。例如，将一套包含脚本和素材的运动实验室 HTML 项目放入库中，插件会自动识别该文件夹并隐藏辅助文件，点击即可在 Obsidian 内打开入口页面；或者利用内置搜索功能，通过关键词快速定位特定课程标题或静态文本，无需在复杂的文件树中手动寻找。

相比其他 HTML 查看插件，其特色在于对文件系统的非侵入性处理与深度集成。它不修改源文件，支持复用标签页、实时刷新资源变更并尽量保留阅读位置。此外，插件遵循 Obsidian 语言设置，提供简体中文界面，并允许将课程深链接复制到 Markdown 笔记中，方便在文档间建立引用关系。

使用前需注意，该插件仅支持桌面端，且目前尚未进入 Obsidian 应用内社区插件注册表，需手动下载文件安装。它不强制资源边界，页面脚本拥有较高权限，仅建议打开可信项目。若依赖实时刷新，需知悉重载会重置页面内未保存的应用状态。此外，搜索索引仅涵盖静态 HTML 文本，由 JavaScript 动态生成的内容不在其中，此类内容需使用页面内搜索功能查找。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


