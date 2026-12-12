---
uid: 1796981845950006
title: "Obsidian 插件：BOOX Notes Sync"
tags: ["第三方工具集成", "图片与PDF", "文件管理", "效率工具", "obsidian插件"]
description: "支持将 BOOX 笔记本、日历备忘录和书籍高亮内容导入为 PDF 和 Markdown 格式，你可以直接从 BOOX 平板或 BOOX 云端读取。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：BOOX Notes Sync

> [!Note] 插件名片
> - 插件名称：BOOX Notes Sync
> - 插件作者：bratet
> - 插件说明：支持将 BOOX 笔记本、日历备忘录和书籍高亮内容导入为 PDF 和 Markdown 格式，你可以直接从 BOOX 平板或 BOOX 云端读取。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '图片与PDF', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bratet/obsidian-boox-cloud-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?boox-cloud-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bratet/obsidian-boox-cloud-sync/master/README.md)



## 概述

BOOX Notes Sync 将 BOOX 墨水屏平板上的手写笔记、日历备忘及书籍高亮内容，直接导入至 Obsidian 库中。手写页面会被渲染为无损 PDF 或 PNG 图片，而书籍标注则转换为包含引文、章节和页码信息的 Markdown 笔记。整个解码与渲染过程均在插件内部完成，无需配置外部服务器、伴侣应用或 API 密钥，实现了从硬件到数字笔记库的无缝迁移。

想象一下，你在平板上用笔记录会议要点或阅读时随手标注重点，随后在电脑端的 Obsidian 中即可直接查阅这些内容。例如，你可以将某本电子书的高亮片段自动整理成结构化的 Markdown 文件，方便后续检索与引用；或者将手写的思维导图以高清 PDF 形式归档，保持原有笔触压力与色彩细节，无需手动截图或转换格式。

与依赖云端 API 的同类工具不同，该插件支持“本地直读”模式，在平板端运行时无需网络登录，数据不离开设备，隐私性更强且能获取未同步至云端的本地数据。其渲染引擎支持无限画布及擦除、移动等复杂笔迹操作，生成的 PDF 保持 226 DPI 高清画质。此外，它严格遵循单向同步原则，绝不反向修改平板或 BOOX 账户中的任何原始数据，确保源文件安全。

使用前需注意，若选择“本地直读”，需在平板上安装 Obsidian 并授予“所有文件访问”权限，且需防止 BOOX 系统冻结 Obsidian 进程。该插件读取的是 BOOX 应用的私有本地数据库，固件更新可能导致格式变更而失效。若你希望将 Obsidian 笔记反向同步回 BOOX 平板，或需要对手写内容进行 OCR 文字识别，此插件并不适用，因为它仅负责导入图像与标注，不提供反向写入或文字转换功能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


