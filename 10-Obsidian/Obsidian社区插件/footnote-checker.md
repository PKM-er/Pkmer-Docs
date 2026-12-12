---
uid: 1796981852792000
title: "Obsidian 插件：Footnote Checker"
tags: ["编辑工具", "文字处理", "学术与科研", "效率工具", "obsidian插件"]
description: "在你的仓库中查找没有对应脚注的脚注标记、没有任何内容指向的脚注、被重复使用的标签以及空的脚注，并直接在原地修复它们。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Footnote Checker

> [!Note] 插件名片
> - 插件名称：Footnote Checker
> - 插件作者：Atlas Creative
> - 插件说明：在你的仓库中查找没有对应脚注的脚注标记、没有任何内容指向的脚注、被重复使用的标签以及空的脚注，并直接在原地修复它们。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编辑工具', '文字处理', '学术与科研', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bzucker4/obsidian-footnote-checker)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?footnote-checker)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bzucker4/obsidian-footnote-checker/master/README.md)



## 概述

Footnote Checker 专为解决 Obsidian 中脚注静默失效的问题而设计。它扫描整个库，精准定位四类常见错误：正文中有标记但缺少对应脚注、存在无标记引用的孤立脚注、同一标签被重复使用以及内容为空的脚注。插件不仅列出问题，还允许你在列表中直接修复，无需手动逐个打开笔记查找。

典型场景包括重新编号脚注后，出现“标记无脚注”与“孤立脚注”并存的情况，插件会智能提示“指向 [^3] 代替”，一键合并两者；或者当你发现阅读视图中脚注消失时，快速定位是哪个标记失效。此外，状态栏会实时显示当前笔记的问题数量，点击即可打开报告，方便快速排查。

相比其他检查工具，它具备更强的上下文感知能力。它能正确识别多行缩进脚注、大小写不敏感的标签，并自动忽略代码块、数学公式及注释中的内容，避免误报。修复操作具备安全性，保存前会重新读取笔记，若内容已变更则中止保存并提示，删除操作也需二次确认，确保数据不丢失。

该插件完全本地运行，无网络请求，注重隐私。但需注意，它仅处理标准脚注语法，不支持内联脚注 `^[text]`。如果你主要使用内联脚注，或不需要批量修复功能，此插件可能价值有限。此外，它不自动修复，所有更改需你确认，适合希望保持对内容完全控制的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


