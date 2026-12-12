---
uid: 1796981871948000
title: "Obsidian 插件：Note-named attachments"
tags: ["文件管理", "效率工具", "obsidian插件"]
description: "新增一个附件保存位置，可将文件保存在与当前笔记同名的同级文件夹中。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note-named attachments

> [!Note] 插件名片
> - 插件名称：Note-named attachments
> - 插件作者：Matt
> - 插件说明：新增一个附件保存位置，可将文件保存在与当前笔记同名的同级文件夹中。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mschmidt/obsidian-note-named-attachments)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-named-attachments)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mschmidt/obsidian-note-named-attachments/master/README.md)



## 概述

Note-named attachments 旨在解决 Obsidian 中附件文件与所属笔记分离存放的问题。其核心功能是自动为当前笔记创建一个同名文件夹，并将新添加的附件直接保存至该文件夹内。例如，当你在 `Notes/Ideas.md` 中插入图片时，文件会被存入 `Notes/Ideas/` 目录。插件会在需要时自动创建文件夹，并交由 Obsidian 处理文件名冲突，确保文件管理逻辑清晰且与笔记内容紧密绑定。

典型使用场景包括整理包含大量截图或引用的研究笔记，或维护个人知识库时希望保持文件结构的直观性。例如，若你正在撰写一篇关于“项目管理”的长文，所有相关的流程图、截图和引用文档都会自动归档到“项目管理”文件夹中，避免了在庞大的全局附件库中反复搜索特定文件，从而让每个笔记的关联资源一目了然。

相比仅依赖全局附件文件夹的默认设置，该插件的特色在于实现了附件与笔记的局部化绑定，无需手动移动文件即可保持结构整洁。值得注意的是，该插件仅改变新附件的保存路径，不会移动或影响库中已有的旧文件。此外，当没有打开具体的 Markdown 笔记时，插件会自动回退到 Obsidian 的标准附件位置，确保在空白状态或处理非笔记文件时依然能正常保存附件。

使用前需注意，启用此功能后，新附件将优先保存在笔记同名文件夹中，这可能改变你原有的文件组织习惯，导致附件分散在不同子目录中。因此，它不适合那些强烈依赖单一集中式附件库、或需要频繁跨笔记批量管理附件文件的用户。如果你更倾向于将所有媒体文件集中在一个固定位置以便统一备份或清理，那么这种分散式的存储策略可能会增加管理复杂度，建议谨慎评估后再启用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


