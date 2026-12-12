---
uid: 1796981877246000
title: "Obsidian 插件：Permanent Links"
tags: ["文件管理", "模板与链接处理", "效率工具", "obsidian插件"]
description: "按需为笔记或附件生成永久密钥，并通过链接访问，无论文件如何移动，链接始终有效。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Permanent Links

> [!Note] 插件名片
> - 插件名称：Permanent Links
> - 插件作者：Michael Naumov
> - 插件说明：按需为笔记或附件生成永久密钥，并通过链接访问，无论文件如何移动，链接始终有效。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mnaoumov/obsidian-permanent-links)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?permanent-links)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mnaoumov/obsidian-permanent-links/master/README.md)



## 概述

Permanent Links 旨在解决 Obsidian 中笔记或附件移动、重命名后，外部链接失效的痛点。它通过为文件生成一个唯一的永久密钥，并复制包含该密钥的链接，确保无论文件在库内如何迁移，原有的书签、邮件或任务管理器中的链接始终能准确打开目标文件，实现了链接与文件路径的解耦。

典型场景如：你将一篇旅行日志笔记分享给同事，随后将其归档至“2024旅行”文件夹。若使用普通路径链接，同事点击后将无法打开；而使用 Permanent Links 生成的链接，即使笔记位置改变，点击后依然能直接定位到该笔记。此外，你甚至可以复制链接指向笔记中的特定标题或段落，方便他人快速跳转到具体内容。

相比同类插件，其特色在于密钥仅在你主动请求时生成，且直接存储在笔记的 YAML 属性中，便于其他工具读取。它还能智能处理文件删除、复制及合并情况：删除文件时链接会明确提示删除时间和最后位置；复制笔记时自动移除重复密钥，确保唯一性；手动修改密钥时提供对话框以保留旧链接有效性，极大提升了链接管理的鲁棒性。

需注意，该插件主要服务于需要长期稳定外部引用的场景。如果你仅在本地 Obsidian 内部使用相对链接，或不需要将笔记链接分享至外部系统，则无需安装。此外，若你的工作流不涉及文件频繁移动或重命名，该插件带来的额外密钥管理可能显得多余。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


