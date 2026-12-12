---
uid: 1796981886042006
title: "Obsidian 插件：Smart Links and Tags"
tags: ["模板与链接处理", "编辑工具", "效率工具", "obsidian插件"]
description: "类 Notion 风格的链接与标签编辑：自定义粘贴 URL 的插入方式，通过对话框编辑链接，使用 @ 符号关联笔记，并从下拉菜单中选取或移除标签。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Smart Links and Tags

> [!Note] 插件名片
> - 插件名称：Smart Links and Tags
> - 插件作者：Sreenivasan AC
> - 插件说明：类 Notion 风格的链接与标签编辑：自定义粘贴 URL 的插入方式，通过对话框编辑链接，使用 @ 符号关联笔记，并从下拉菜单中选取或移除标签。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['模板与链接处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sreenivasanac/smart-links-and-tags)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?smart-links-and-tags)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sreenivasanac/smart-links-and-tags/master/README.md)



## 概述

Smart Links and Tags 旨在为 Obsidian 引入类似 Notion 的现代化编辑体验，核心在于简化链接与标签的处理流程。它允许用户在粘贴 URL 时选择插入方式，支持通过弹窗直接编辑外部链接而不必手动修改 Markdown 源码，并提供了基于 `@` 符号的快速笔记引用以及基于 `#` 符号的标签选择器。所有功能均可在设置中独立开启或关闭，让你能按需定制编辑习惯，无需一次性适应所有新交互。

在日常写作中，当你需要插入一个外部资源时，粘贴链接后只需按回车即可自动生成带有页面标题的超链接，避免了手动查找标题的繁琐。若需修改某个已存在的链接，鼠标悬停即可点击编辑按钮，在弹出的对话框中直接更改显示文本或 URL。此外，输入 `@` 能迅速从最近打开的笔记中检索并插入引用，输入 `#` 则能按使用频率列出所有标签，极大提升了组织内容的效率。

相比其他同类插件，该工具在细节处理上更具人性化。例如，它智能识别上下文，确保在邮箱地址等包含 `@` 的场景下不误触发笔记引用列表；在标签选择器中，它支持嵌套标签和非英文字符，并实时显示标签使用次数，帮助保持标签体系的一致性。此外，它还能解决行首 `#` 被误识别为大标题的视觉干扰问题，保持排版整洁。

需要注意的是，部分依赖鼠标悬停的功能（如链接编辑和标签删除按钮）在移动端或无鼠标环境下可能无法使用，主要适用于桌面端操作。如果你习惯纯键盘流且完全不需要图形化界面辅助，或者对 Markdown 源码有极高控制欲，该插件的弹窗交互可能会显得多余。此外，若你依赖其他插件实现特定的链接渲染逻辑，需检查是否存在冲突。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


