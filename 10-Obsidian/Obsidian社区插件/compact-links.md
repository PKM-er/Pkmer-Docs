---
uid: 1796981847870000
title: "Obsidian 插件：Compact Links"
tags: ["界面优化", "样式与美化", "模板与链接处理", "obsidian插件"]
description: "以紧凑格式显示链接，减少打字时的视觉干扰。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Compact Links

> [!Note] 插件名片
> - 插件名称：Compact Links
> - 插件作者：uofishbox
> - 插件说明：以紧凑格式显示链接，减少打字时的视觉干扰。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '样式与美化', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/uofishbox/obsidian-compact-links)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?compact-links)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/uofishbox/obsidian-compact-links/master/README.md)



## 概述

Compact Links 旨在解决 Obsidian 编辑器中链接和图片描述过长导致的视觉杂乱问题。其核心功能是将带别名的内部链接、外部 Markdown 链接以及图片的替代文本进行紧凑化显示。在默认状态下，插件会隐藏冗长的笔记标题、URL 或过长的图片描述，仅保留简短的别名或域名。当你将光标定位在隐藏部分时，完整内容会自动展开，方便你随时查看或编辑，无需手动切换视图或记忆完整路径。

这一功能在撰写长文档或管理大量引用时尤为实用。例如，当你在文章中频繁引用一个标题极长的笔记时，编辑器中只显示简短的别名，保持了行宽整洁；或者在整理参考文献时，外部链接仅显示域名（如 github.com）或省略号，避免了长 URL 破坏排版结构。只有当你需要确认具体地址或修改链接指向时，光标悬停即可还原完整信息，实现了“平时简洁，用时详尽”的平衡。

相比其他仅做静态截断的插件，Compact Links 的特色在于其动态交互机制。它支持多种外部链接显示模式，包括仅显示域名或完全隐藏 URL，并针对 CJK 字符进行了长度计算优化，确保中文环境下截断更合理。此外，它明确区分了 Markdown 图片嵌入与 Wiki 链接嵌入，仅对前者进行 alt 文本压缩，这种精细的控制粒度使得它在处理混合内容时更加稳健，不会误伤其他类型的笔记元素。

使用前需注意，该插件主要优化编辑体验，对阅读模式下的最终渲染效果无影响。它不适用于那些需要始终完整展示所有 URL 或标题的场景，例如用于生成特定格式导出文件的笔记。此外，由于它依赖于光标位置触发展开，在快速浏览大量链接时可能会因频繁的光标移动而产生视觉跳动，建议配合鼠标点击或键盘导航习惯使用，以获得最佳体验。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


