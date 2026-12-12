---
uid: 1796981888099000
title: "Obsidian 插件：TextPack"
tags: ["文件管理", "搜索与排序", "效率工具", "obsidian插件"]
description: "把笔记和文件夹打包成可搜索的 .textpack 归档（TextBundle 格式），并在专属视图中阅读、搜索、编辑和管理它们。支持与 .textbundle 文件夹互相转换。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TextPack

> [!Note] 插件名片
> - 插件名称：TextPack
> - 插件作者：tlwt
> - 插件说明：把笔记和文件夹打包成可搜索的 .textpack 归档（TextBundle 格式），并在专属视图中阅读、搜索、编辑和管理它们。支持与 .textbundle 文件夹互相转换。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '搜索与排序', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tlwt/obsidian-plugin-textpack)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?textpack)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tlwt/obsidian-plugin-textpack/master/README.md)



## 概述

TextPack 允许将笔记或文件夹打包成标准的 .textpack 档案，将其从 Vault 索引中移除，从而解决旧项目或会议记录杂乱、干扰全局搜索的问题。打包后，你仍可在专属视图中阅读、搜索、编辑和重新组织档案内容，实现“归档但不失联”的管理模式，且全程离线运行，支持桌面与移动端。

典型场景包括整理已完成的项目或旅行记录。例如，你可以将某个文件夹右键归档为 .textpack，此时该文件夹从文件列表和图谱中消失，不再干扰日常笔记的搜索；若需回顾，直接点击档案文件即可在视图中打开，支持全文高亮搜索及 PDF 文本提取，甚至可以直接在档案内修改 Markdown 并保存。

相比同类插件，TextPack 的核心优势在于其基于开放的 TextBundle 标准，生成的档案可被 Bear、iA Writer 等外部应用直接读取，并支持一键转换为普通 .textbundle 文件夹。此外，它提供了强大的档案内搜索能力，支持跨所有档案的全局检索，且无需依赖网络或外部服务，隐私性极高。

使用前需注意，档案内的 Dataview 查询、Meta Bind 字段及其他依赖 Obsidian 索引的插件功能将失效。若你主要依赖 Dataview 进行数据管理，或需要频繁与其他插件联动，此插件可能不适合。此外，虽然支持同步，但建议在多设备编辑同一档案前确认状态，以避免冲突。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


