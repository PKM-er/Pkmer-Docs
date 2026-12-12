---
uid: 1796981846868000
title: "Obsidian 插件：Chinese Glossary Hover"
tags: ["学习与教育", "文字处理", "界面优化", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Chinese Glossary Hover

> [!Note] 插件名片
> - 插件名称：Chinese Glossary Hover
> - 插件作者：Rion
> - 插件说明：
> - 插件分类：['学习与教育', '文字处理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mffeiron-ai/obsidian-chinese-glossary-hover)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?chinese-glossary-hover)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mffeiron-ai/obsidian-chinese-glossary-hover/master/README.md)



## 概述

Chinese Glossary Hover 允许你利用现有的 Markdown 笔记作为词典，在阅读视图和实时预览中为特定术语提供悬浮解释卡片。它无需学习新的语法，也无需数据库支持，只需指定一个包含词条定义的普通笔记，插件即可自动识别文本中的对应术语。所有解释均基于本地解析，不修改源文件内容，确保笔记的原始数据保持完整，同时让你无需离开当前页面即可快速查阅定义。

典型场景包括维护个人知识库或专业领域笔记。例如，在撰写技术文档时，你可以将“渲染管线”等术语存入词典，当鼠标悬停在正文中的该词上时，即刻显示其简要定义和详细背景；或者在记录项目笔记时，利用文件夹范围功能，让同一术语在不同项目目录下显示不同的解释，避免概念混淆。

与同类插件相比，其核心特色在于“范围感知”机制。通过设定“项目/术语”的格式，插件能根据当前笔记所在的顶层文件夹自动匹配最相关的定义，若无匹配则回退到“全局”条目。此外，它完全离线运行，不发送任何网络请求，且支持移动端使用。对于实时预览模式，它仅高亮用双花括号包裹的术语，避免了自动匹配对输入体验的干扰，这种设计既保证了阅读时的流畅性，又保留了编辑时的可控性。

使用前需注意，词典文件必须是有效的 Markdown 格式，且词条需遵循特定的二级标题结构，格式错误会导致该条目被忽略。该插件不适合需要自动从网络获取定义的场景，也不支持复杂的数据库查询。如果你希望插件能自动扫描并解释所有未知词汇，或者需要跨库同步词典数据，它可能无法满足需求。此外，在实时预览模式下，必须手动添加标记才能触发悬浮效果，这要求用户养成标记关键术语的习惯。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


