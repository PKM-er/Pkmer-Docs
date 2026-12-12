---
uid: 1796981886995006
title: "Obsidian 插件：T3 Attachment Tools"
tags: ["文件管理", "图片与PDF", "效率工具", "obsidian插件"]
description: "附件的右键菜单操作。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：T3 Attachment Tools

> [!Note] 插件名片
> - 插件名称：T3 Attachment Tools
> - 插件作者：Tomas Nilsson
> - 插件说明：附件的右键菜单操作。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/triplestepab/t3-attachment-tools)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?t-three-attachment-tools)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/triplestepab/t3-attachment-tools/master/README.md)



## 概述

T3 Attachment Tools 旨在解决 Obsidian 中附件文件命名混乱、存放位置分散的问题。它通过右键菜单提供批量重命名和移动功能，允许用户利用可配置的变量模式，将附件按照统一规则整理到指定目录。核心能力在于自动识别当前笔记上下文，结合文件名、日期、序号等动态生成新路径，并配合 Obsidian 的自动链接更新机制，确保笔记内的引用始终有效。

典型场景包括整理截图或下载文件。例如，当一篇笔记嵌入了三张来自不同文件夹的截图时，使用默认模式 `{documentpath}/{documentname}-pic-{number}.{extension}`，插件会将它们统一移动到笔记所在目录，并重命名为 `笔记名-pic-1.png` 至 `笔记名-pic-3.png`。另一个例子是归档 PDF 文档，利用 `{lastmodified}` 变量，可以将附件按修改日期自动归类到以年月命名的子文件夹中，实现时间维度的有序管理。

相比其他仅支持简单重命名的插件，T3 提供了更灵活的变量过滤与路径解析能力。它支持多达四个预设模式，并允许在变量后添加正则表达式进行字符筛选，例如仅保留字母和空格，自动剔除数字和特殊符号。此外，它支持自定义日期格式和多层级目录变量，能够精细控制附件最终落地的具体路径结构，适应复杂的知识库整理需求。

使用前需注意，该插件依赖 Obsidian 的“自动更新内部链接”功能，若关闭此设置，移动附件后笔记内的嵌入图片可能会失效。此外，由于涉及批量文件操作，建议在重要数据前做好备份。它不适合需要复杂脚本逻辑或跨库批量处理的场景，主要服务于单库内基于笔记上下文的附件规范化整理需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


