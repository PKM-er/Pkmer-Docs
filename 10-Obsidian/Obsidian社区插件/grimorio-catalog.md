---
uid: 1796981854038000
title: "Obsidian 插件：Grimorio Catalog"
tags: ["图片与PDF", "搜索与排序", "文件管理", "模板与链接处理", "obsidian插件"]
description: "浏览本地 Grimorio 图像库，搜索注释，并将引用链接到笔记。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Grimorio Catalog

> [!Note] 插件名片
> - 插件名称：Grimorio Catalog
> - 插件作者：Arddhu
> - 插件说明：浏览本地 Grimorio 图像库，搜索注释，并将引用链接到笔记。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图片与PDF', '搜索与排序', '文件管理', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/arddhu-hub/grimorio-catalog)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?grimorio-catalog)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/arddhu-hub/grimorio-catalog/master/README.md)



## 概述

Grimorio Catalog 旨在解决在 Obsidian 中管理本地图像库的痛点，允许用户直接在笔记应用中浏览 Grimorio 图像库，而无需为每张图片创建单独的 Markdown 文件。通过创建特殊的 `.grimorio` 文档并连接包含 `library.json` 的库文件夹，你可以搜索文件名、标签、注释及关联笔记链接，同时支持独立切换显示文件名、标签和注释预览，实现高效的内容检索与引用。

典型使用场景包括整理个人灵感图库或学术资料。例如，当你需要回顾某组设计草图时，可以直接在 Obsidian 中分页浏览缩略图，并通过滑块即时调整 120 至 360 像素的显示大小，无需重新加载图像。另一个场景是快速定位特定素材，你可以通过过滤标签或搜索注释内容，直接找到相关图片并链接到现有的笔记中，保持知识库的结构化关联。

相比其他同类插件，其特色在于深度整合了 Grimorio 的本地工作流，支持在图像下方直接编辑注释，并具备草稿恢复和冲突检测功能，确保数据完整性。此外，每个 `.grimorio` 文档独立保存连接配置和显示偏好，如缩略图大小，使得不同库或不同视图的设置互不干扰。这种设计允许用户在保持 Obsidian 笔记核心地位的同时，无缝接入外部图像管理工具，且所有操作均在本地完成，无网络服务依赖。

需要注意的是，该插件目前仅支持 Windows 平台，且已停止维护，被 Grimarium 取代。它要求本地运行兼容的 Grimorio 实例才能编辑注释或查看原图，标准版 Grimorio 需额外补丁支持。如果你需要跨平台支持、移动端使用，或希望完全脱离外部应用独立管理图像，此插件并不适合。此外，它不处理图像导入，仍依赖 Grimorio 自身的捕获流程，且大库扫描频率固定为每 15 秒一次。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


