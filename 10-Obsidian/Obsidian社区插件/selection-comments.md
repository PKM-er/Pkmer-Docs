---
uid: 1796981885027000
title: "Obsidian 插件：Selection Comments"
tags: ["文字处理", "界面优化", "效率工具", "obsidian插件"]
description: "在侧边栏中，为选中的文本或整篇笔记添加本地讨论线程、回复和表情回应。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Selection Comments

> [!Note] 插件名片
> - 插件名称：Selection Comments
> - 插件作者：ke xue
> - 插件说明：在侧边栏中，为选中的文本或整篇笔记添加本地讨论线程、回复和表情回应。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文字处理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kexue-nju/selection-comments)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?selection-comments)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kexue-nju/selection-comments/master/README.md)



## 概述

Selection Comments 允许你在 Obsidian 中对选中的文字或整篇笔记添加本地评论、回复及表情回应。所有讨论内容均存储在本地，不会修改原始 Markdown 文件，确保笔记源文件保持完整。该插件通过侧边栏将引用原文、讨论线程和回复集中展示，让你在不离开编辑界面的情况下，对特定段落进行标注和互动，实现类似文档协作的批注体验。

典型场景包括个人知识管理时的自我反思，或与他人共享笔记时的轻量级讨论。例如，你可以选中一段复杂的理论描述，添加一条评论解释其背景，并在后续阅读时通过侧边栏快速回顾这些笔记；或者在整理会议纪要时，针对某条待办事项添加回复，记录后续跟进计划。这种结构化的批注方式比直接在正文中插入高亮或脚注更清晰，且不会干扰正文的阅读流。

与仅支持高亮或简单注释的插件不同，Selection Comments 提供了完整的对话线程功能，支持多层级回复和原地编辑。其锚定机制利用引用文本及上下文定位内容，即使原文发生轻微修改，讨论仍可在侧边栏中访问。此外，插件完全离线运行，数据仅保存在本地 `data.json` 中，不涉及任何服务器传输，特别适合注重隐私和个人数据安全的用户。界面采用简体中文，操作逻辑直观，无需复杂配置即可上手。

需要注意的是，该插件目前仅支持桌面端运行，且主要设计用于个人使用。由于锚定依赖文本匹配，若原文被大幅重写或删除，关联的讨论可能无法自动跳回原文，但仍保留在侧边栏列表中。它不适合需要实时多人协作、云端同步或复杂权限管理的团队场景。建议定期备份包含 `data.json` 的插件数据目录，以防评论丢失。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


