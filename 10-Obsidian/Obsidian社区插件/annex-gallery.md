---
uid: 1796981844342004
title: "Obsidian 插件：Annex Gallery"
tags: ["图片与PDF", "文件管理", "导航与状态栏", "第三方工具集成", "obsidian插件"]
description: "把 git-annex 管理的图片文件夹变成画廊：自动生成缩略图和配套的 Markdown 元数据，执行 git-annex 操作，并在状态栏追踪未提交或 annex 缺失的文件。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Annex Gallery

> [!Note] 插件名片
> - 插件名称：Annex Gallery
> - 插件作者：Maxim
> - 插件说明：把 git-annex 管理的图片文件夹变成画廊：自动生成缩略图和配套的 Markdown 元数据，执行 git-annex 操作，并在状态栏追踪未提交或 annex 缺失的文件。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图片与PDF', '文件管理', '导航与状态栏', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/flmaximwang/ObsidianPlugin-AnnexGallery)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?annex-gallery)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/flmaximwang/ObsidianPlugin-AnnexGallery/master/README.md)



## 概述

Annex Gallery 将受 git-annex 管理的图像文件夹转化为直观的卡片画廊，解决海量科研图像难以快速检索与预览的痛点。它自动为常见图片格式生成缩略图及 Markdown 元数据，将文件名中的关键信息提取并展示在卡片上。用户可按样品、日期或特定参数进行筛选，实现从“逐层点开文件夹”到“一眼锁定目标”的效率跃升，同时保持底层仓库结构的完整性。

典型场景如材料科学或生物医学研究：当你拥有数千张按复杂命名规则存储的显微图像时，无需在终端反复输入命令或手动浏览目录树。只需运行初始化命令，插件即可将当前 Vault 根目录整理为规范的 git + git-annex 仓库。随后，通过右键菜单生成元数据并创建画廊，所有图像便以卡片墙形式平铺展示，配合状态栏实时显示的未提交或文件缺失计数，让数据状态一目了然。

相比同类插件，其核心特色在于深度集成 git-annex 工作流，支持通过右键菜单直接执行 Add、Get、Drop、Lock 等操作，无需切换至终端。此外，元数据提取完全基于可配置的预设文件，适应任意命名约定。值得注意的是，该插件直接调用本地 git 和 git-annex 二进制文件，并依赖 ImageMagick 生成缩略图，因此要求系统环境具备相应依赖，且仅支持桌面端运行。

使用前需注意，插件界面文案目前仅支持英文，且要求本机已安装 git、git-annex 及 ImageMagick 7。它不适合需要移动端同步或希望完全脱离命令行依赖的用户。对于非图像类数据或不需要版本控制管理的简单图片浏览需求，此插件可能显得过于复杂，建议仅用于已建立 git-annex 工作流的专业数据管理场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


