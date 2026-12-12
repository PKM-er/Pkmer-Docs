---
uid: 1796981885089010
title: "Obsidian 插件：Send to Rune and Quill"
tags: ["移动端优化", "图片与PDF", "第三方工具集成", "效率工具", "obsidian插件"]
description: "在 iPhone 和 iPad 上，将 Markdown 笔记以 PDF 格式发送到 Rune & Quill。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Send to Rune and Quill

> [!Note] 插件名片
> - 插件名称：Send to Rune and Quill
> - 插件作者：lawley
> - 插件说明：在 iPhone 和 iPad 上，将 Markdown 笔记以 PDF 格式发送到 Rune & Quill。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['移动端优化', '图片与PDF', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/christopherlawley/obsidian-rune-quill)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?runepen-import)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/christopherlawley/obsidian-rune-quill/master/README.md)



## 概述

Send to Rune and Quill 专为 iPhone和 iPad 用户设计，解决 Obsidian 笔记无法直接同步至 Rune & Quill 应用的问题。其核心功能是将 Markdown 笔记转换为 PDF 格式，并通过系统分享机制发送至 Rune & Quill，让你能在阅读应用中继续批注和标记内容。

典型场景包括在通勤路上查看工作文档或复习学习笔记。例如，你可以在 Obsidian 中打开一篇技术文章，通过命令面板执行“Send to Rune and Quill”，然后在系统分享菜单中选择 Rune & Quill。应用会引导你完成导入，若你在插件设置中预设了如 `Projects/Work` 这样的文件夹路径，笔记将自动归入该目录，无需手动查找位置。

相比其他同步方案，该插件具有极高的隐私安全性，它仅在内存中生成临时文件，不修改原笔记、不写入副本、不收集任何遥测数据，也不发起额外的网络请求。此外，它智能处理笔记内容：自动忽略 YAML 属性，将 Wiki 链接和内嵌内容渲染为纯文本，同时保留标准 Markdown 链接和公共图片 URL，确保 PDF 转换后的阅读体验完整。

使用前请注意，该插件仅支持单次发送一个笔记，且文件大小限制在 2 MiB 以内。它不会同步关联笔记或库内附件，这些内容仍保留在 Obsidian 中。如果你需要双向同步、批量传输或离线自动备份功能，此插件并不适合。此外，Rune & Quill 目前仅向 TestFlight 参与者开放，需单独获取访问权限。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


