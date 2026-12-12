---
uid: 1796981879310002
title: "Obsidian 插件：Property File Colors"
tags: ["样式与美化", "文件管理", "界面优化", "obsidian插件"]
description: "利用 frontmatter 属性和可自定义的文件夹命名规则，在文件浏览器中为文件和文件夹着色。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Property File Colors

> [!Note] 插件名片
> - 插件名称：Property File Colors
> - 插件作者：امیرحسین علینقی
> - 插件说明：利用 frontmatter 属性和可自定义的文件夹命名规则，在文件浏览器中为文件和文件夹着色。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '文件管理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/alinaghi-git/property-file-colors)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?property-file-colors)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/alinaghi-git/property-file-colors/master/README.md)



## 概述

Property File Colors 旨在解决 Obsidian 文件列表中视觉层级单一的问题，它允许用户根据笔记的 YAML frontmatter 属性或文件夹名称，为文件资源管理器中的标签文字赋予不同颜色。该插件的核心机制是读取笔记元数据中的特定字段（如 type 或 reference_type），或匹配文件夹的命名规则，从而在左侧边栏直观地呈现分类色彩。这种设计不改变文件实际名称或内容，仅通过视觉区分帮助用户快速识别笔记类型，让庞大的知识库在浏览时更具结构感和可读性。

在实际使用中，你可以为不同类型的笔记设定专属颜色。例如，将标记为 `type: project` 的项目笔记显示为蓝色，将 `type: person` 的人物笔记显示为绿色，或者将名为 `References` 的文件夹统一标记为灰色。这样，当你在文件树中快速扫描时，无需打开笔记即可通过颜色瞬间判断其属性。这种视觉线索特别适合管理包含多种类型（如会议记录、灵感、参考文献）的大型库，让分类逻辑一目了然。

与同类插件相比，该工具的特色在于其轻量级与本地化特性。它完全在本地运行，不向任何外部服务发送库数据，确保隐私安全。同时，它提供了灵活的规则优先级控制，支持通过“上移/下移”调整规则顺序，且首个匹配规则生效，这允许用户构建复杂的分类逻辑。此外，它支持大小写不敏感匹配，降低了配置门槛，且不会修改笔记正文或 frontmatter 内容，避免了数据被意外篡改的风险。

需要注意的是，该插件仅对 Markdown 文件的 frontmatter 属性生效，且颜色仅应用于文件资源管理器的标签文字，不影响笔记内部标题或正文样式。如果你的需求是改变笔记正文的字体颜色、背景色，或者希望根据笔记内容而非元数据自动着色，此插件并不适合。此外，由于规则基于精确匹配，配置时需确保属性键值拼写正确，建议在启用后通过命令面板刷新颜色以确认效果。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


