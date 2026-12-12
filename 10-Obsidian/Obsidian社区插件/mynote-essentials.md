---
uid: 1796981869167002
title: "Obsidian 插件：MyNote Essentials"
tags: ["文件管理", "编辑工具", "第三方工具集成", "效率工具", "obsidian插件"]
description: "拖拽文件和文件夹自定义排序，用工具栏编辑笔记，应用 MyNote 预设，并通过 Git 推送仓库变更。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：MyNote Essentials

> [!Note] 插件名片
> - 插件名称：MyNote Essentials
> - 插件作者：beyondxinxin
> - 插件说明：拖拽文件和文件夹自定义排序，用工具栏编辑笔记，应用 MyNote 预设，并通过 Git 推送仓库变更。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '编辑工具', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/beyondxinxin/ObsidianEssentials)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mynote-essentials)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/beyondxinxin/ObsidianEssentials/master/README.md)



## 概述

MyNote Essentials 旨在解决 Obsidian 中文件排序固定、编辑工具单一及多设备同步繁琐的痛点。它提供拖拽重排文件与文件夹的功能，让用户能自定义库内顺序；内置编辑工具栏提升笔记撰写效率；并集成 Git 同步机制，支持将本地变更推送至远程仓库或拉取更新，实现版本控制下的数据同步。

想象你正在整理一个大型项目库，可以将核心文档拖拽至顶部，并将归档资料移至底部，形成符合个人逻辑的视觉层级。在撰写长文时，通过工具栏快速插入格式或调整样式，无需记忆快捷键。若需将最新笔记备份至 GitHub，只需点击“上传”即可自动提交并推送，确保云端数据与本地一致。

相比同类插件，其特色在于将文件排序、编辑辅助与 Git 同步整合于一体，且提供专属的 MyNote 预设。该预设会自动关闭 Obsidian 原生同步、文件恢复及删除确认功能，以适配特定工作流。此外，插件在上传时会自动将 `.obsidian` 目录加入 `.gitignore` 并停止跟踪，确保配置数据保留在本地，避免多设备间因设置冲突导致的问题。

使用前需注意，该预设会禁用部分原生安全功能，如文件恢复和删除确认，误操作可能导致数据丢失，建议先备份。此外，Git 同步要求用户具备基本的版本控制知识，若本地与远程提交发生分歧，需手动合并后再同步。不适合依赖 Obsidian 原生云同步、或希望保留所有默认安全提示且无 Git 使用习惯的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


