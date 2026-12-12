---
uid: 1796981851299000
title: "Obsidian 插件：Editable Screenshots"
tags: ["图片与PDF", "编辑工具", "效率工具", "obsidian插件"]
description: "给截图加上步骤标记、高亮、箭头和马赛克，保存后依然可以编辑。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Editable Screenshots

> [!Note] 插件名片
> - 插件名称：Editable Screenshots
> - 插件作者：Maximilian Eichner
> - 插件说明：给截图加上步骤标记、高亮、箭头和马赛克，保存后依然可以编辑。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图片与PDF', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/venosta-web/editable-screenshots)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?editable-screenshots)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/venosta-web/editable-screenshots/master/README.md)



## 概述

Editable Screenshots 允许你在 Obsidian 中直接对截图进行标注，支持添加步骤标记、高亮、箭头和像素化模糊，并允许裁剪图片。其核心优势在于所有标记在保存后依然保持可编辑状态：你可以随时重新打开图片，移动、删除或重新编号标记，甚至调整裁剪范围，而无需重新截取屏幕。

典型使用场景包括制作软件操作指南或教程文档。例如，当你需要展示一个多步骤的设置流程时，可以使用“截图序列”功能将多张静态截图合并为一个循环播放的动画，步骤标记会自动跨帧连续编号。另一个场景是隐私保护，你可以对截图中的敏感信息（如密码或地址）进行像素化处理，快速生成适合公开分享的演示图片。

相比其他截图标注工具，该插件生成的图片在笔记中嵌入的是带有标记的普通图像，因此在 GitHub、导出文档或没有安装该插件的设备上也能正常显示，无需依赖插件环境。此外，它具备智能文件管理机制，即使图片在外部被重命名或移动，插件也能通过指纹识别找回原始文件，确保标记不丢失。对于新安装的用户，默认采用“安全”像素化模式，会将模糊效果直接烧录到原图中，防止原始敏感信息泄露。

使用前需注意，插件会在图片旁生成包含原始文件和编辑数据的 JSON 文件，若使用“可逆”像素化模式，原始文件夹中仍保留未模糊的图片，切勿同步该文件夹至公开位置。该插件不支持编辑 GIF 等动态图片（除非是插件生成的序列），且要求 Obsidian 版本在 1.13 及以上。如果你只需要一次性静态标注，或不需要在笔记内反复修改标记，则无需安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


