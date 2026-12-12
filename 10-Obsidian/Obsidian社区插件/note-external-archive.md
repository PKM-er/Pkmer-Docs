---
uid: 1796981844519000
title: "Obsidian 插件：Archive Outside Vault"
tags: ["文件管理", "备份与恢复", "效率工具", "obsidian插件"]
description: "将仓库外的笔记和文件夹归档到外部镜像文件夹，移除前逐字节校验，并为关联笔记生成指针笔记。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Archive Outside Vault

> [!Note] 插件名片
> - 插件名称：Archive Outside Vault
> - 插件作者：Marshall
> - 插件说明：将仓库外的笔记和文件夹归档到外部镜像文件夹，移除前逐字节校验，并为关联笔记生成指针笔记。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '备份与恢复', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zyx954/obsidian-note-external-archive)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-external-archive)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zyx954/obsidian-note-external-archive/master/README.md)



## 概述

Archive Outside Vault 将不再需要的笔记或文件夹移至库外部的镜像目录，而非直接删除。它通过逐字节校验确保归档副本完整无误后才移除原文件，并在库内生成指向外部文件的指针笔记，从而保持原有链接不断裂，实现安全的外部归档。

典型场景包括清理大型项目文档或整理旧版笔记。例如，当你完成一个研究项目后，可将整个项目文件夹归档到外部硬盘，同时保留库内链接以方便后续引用；或者在整理个人知识库时，将过时的参考材料移出主库，保持工作区整洁而不丢失数据。

相比同类插件，其核心特色在于严格的“先验证后移除”机制，彻底杜绝数据丢失风险。镜像路径结构让用户能清晰追溯文件来源，且支持将归档文件夹作为独立库打开进行检索。此外，它自动处理同名文件冲突，并智能生成指针笔记，确保 Obsidian 的链接重写机制正常工作，无需手动修复断链。

使用前需在设置中指定库外的归档根路径，该操作仅支持桌面端。注意，若归档的笔记被库内其他笔记链接，会生成指针笔记，建议将指针文件夹加入排除列表以避免干扰搜索和图谱。此插件不适合需要频繁在库内外双向同步编辑的场景，也不支持移动端，仅作为单向归档工具使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


