---
uid: 1796981845619000
title: "Obsidian 插件：Better Images"
tags: ["文件管理", "图片与PDF", "效率工具", "obsidian插件"]
description: "将粘贴到画布上的图片自动整理到旁边的文件夹中，并在没有任何画布或笔记再使用这些图片时，将它们移入回收站。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Better Images

> [!Note] 插件名片
> - 插件名称：Better Images
> - 插件作者：mkrullmann
> - 插件说明：将粘贴到画布上的图片自动整理到旁边的文件夹中，并在没有任何画布或笔记再使用这些图片时，将它们移入回收站。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/krullmensch/better-images)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?better-images)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/krullmensch/better-images/master/README.md)



## 概述

Better Images 旨在解决 Obsidian 画布中图片杂乱无章的问题。其核心功能是将粘贴或拖入画布的新图片自动整理到指定文件夹，例如画布同级的 `attachments` 目录，并同步更新画布内的链接。此外，它还提供了清理机制，当图片不再被任何画布或笔记引用时，可将其移入回收站，从而保持库文件的整洁有序。

想象你正在制作一个项目情绪板，不断将新的参考图拖入画布。启用该插件后，这些新图片会自动归入统一文件夹，避免散落在根目录。另一个场景是当你从画布中移除一张废弃图片，且确认没有其他笔记引用它时，插件会在短暂延迟后自动将其清理，无需你手动逐个查找并删除孤立文件。

相比其他仅负责移动文件的插件，Better Images 具备智能判断能力。它只处理最近两分钟内创建的新图片，避免干扰旧文件；同时，它严格限制在画布节点和标准嵌入链接范围内工作，不会扫描整个库寻找历史遗留的无用文件。这种保守策略确保了操作的安全性和可预测性，让你放心启用自动清理功能。

需要注意的是，该插件仅识别 Obsidian 标准解析的图片引用，若图片仅通过 HTML 标签引用，则会被视为未使用而可能被清理。此外，清理功能默认关闭，需手动开启。如果你依赖 HTML 嵌入图片，或希望插件能自动清理库中所有长期未使用的旧文件，那么 Better Images 并不适合你的需求，因为它不会主动扫描和删除历史遗留的孤立文件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


