---
uid: 1796981865661000
title: "Obsidian 插件：Medical Image Finder Mobile"
tags: ["移动端优化", "搜索与排序", "图片与PDF", "自动化与AI", "学术与科研", "obsidian插件"]
description: "移动端适配（iPadOS & Android）的医学图像查找工具，集成 DuckDuckGo 搜索、AI 视觉扫描、快速批量审阅及点位级笔记插入功能。 - 本插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Medical Image Finder Mobile

> [!Note] 插件名片
> - 插件名称：Medical Image Finder Mobile
> - 插件作者：Atharva Savnerkar 
> - 插件说明：移动端适配（iPadOS & Android）的医学图像查找工具，集成 DuckDuckGo 搜索、AI 视觉扫描、快速批量审阅及点位级笔记插入功能。 - 本插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['移动端优化', '搜索与排序', '图片与PDF', '自动化与AI', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ayush4265/medical-image-finder-mobile)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?medical-image-finder-mobile)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ayush4265/medical-image-finder-mobile/master/README.md)



## 概述

Medical Image Finder Mobile 专为医学学生和临床医生打造，核心功能是让 iPad和 Android 用户能在 Obsidian 内直接搜索并插入医学图片。它默认使用无需 API 密钥的 DuckDuckGo 图片搜索，并支持切换至 Bright Data、Brave 或 Wikimedia Commons 等引擎。插件内置解剖、放射、组织病理等七种医学模式筛选，能自动获取高分辨率原图，并在预览时显示尺寸警告，确保插入笔记的图片清晰可用，解决移动端找图难、画质低且操作繁琐的痛点。

典型场景如你在撰写病例笔记时，选中一段关于“心肌梗死心电图表现”的文字，直接调用“查找图片”命令，插件会立即返回相关的高清心电图或解剖图。你可以利用快速批量审查功能，在侧边栏滑动预览多张候选图，通过触摸按钮确认选择，最后将图片精准插入到当前段落或列表项中。整个过程无需切换应用，特别适合在图书馆或病房等移动办公场景下快速构建图文并茂的医学笔记。

相比同类插件，其最大特色是完全为移动端触控优化，拥有大尺寸触摸目标和明确的预览、来源按钮，避免了桌面端依赖悬停或双击的交互逻辑。此外，它提供离线扫描规则引擎，无需联网即可初步分析笔记内容，或可选配 Gemini API 进行自动化视觉扫描。图片保存时采用 SHA-256 哈希去重，自动存入指定附件文件夹，有效防止库内重复文件堆积，保持 Vault 整洁。

使用前需注意，虽然默认搜索免费，但使用 Bright Data 等高级引擎需配置相应密钥。该插件主要服务于医学领域的图片检索与整理，若你的需求是通用图片搜索、非医学领域的素材管理，或需要复杂的图片后期编辑功能，此插件可能并不适合。它专注于“找图”与“插入”的闭环，而非图片处理工具，请根据实际需求判断是否安装。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


