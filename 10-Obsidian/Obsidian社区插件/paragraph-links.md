---
uid: 1796981876756000
title: "Obsidian 插件：Paragraph Links"
tags: ["模板与链接处理", "编辑工具", "效率工具", "obsidian插件"]
description: "通过每段旁边的小图标，在同一笔记的段落之间创建双向链接。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Paragraph Links

> [!Note] 插件名片
> - 插件名称：Paragraph Links
> - 插件作者：Edmond Dantes
> - 插件说明：通过每段旁边的小图标，在同一笔记的段落之间创建双向链接。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['模板与链接处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/montecristo20205/obsidian_extension)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?paragraph-links)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/montecristo20205/obsidian_extension/master/README.md)



## 概述

Paragraph Links 旨在解决同一笔记内部段落间缺乏关联的问题。它通过在每个段落末尾添加一个小图标，允许用户建立双向且多对多的段落链接。与标准的页面链接不同，这些连接不嵌入正文文本中，而是独立于内容存在，从而保持笔记正文的整洁，同时实现段落间的快速跳转与关联管理。

典型的使用场景包括构建长文逻辑结构或整理复杂笔记。例如，在撰写长篇报告时，你可以将“结论”段落与前面的“数据支持”段落直接关联，点击图标即可在两者间无缝切换；或者在整理会议记录时，将某个具体行动项与对应的背景讨论段落链接，方便后续回溯上下文，而无需在文中插入额外的文字标记。

该插件的核心特色在于链接的稳定性与双向同步机制。链接绑定的是段落的唯一 ID而非文本内容，因此即使你修改了段落文字，链接依然有效；即使存在多个相同文本的段落，也能被准确区分。此外，链接是双向的，当 A 链接到 B 时，B 端也会自动显示该连接，删除操作同样双向生效，确保了数据的一致性。

需要注意的是，该功能目前仅在实时预览和源码模式下可用，不支持阅读视图。所有链接数据（包括 ID 和关联关系）都直接存储在 Markdown 文件的 Frontmatter 中，这意味着如果你手动删除了段落末尾的 `^blockid` 标记，链接会失效并显示为缺失状态。此外，链接仅限于同一文件内的段落，无法跨文件建立连接，因此不适合需要跨笔记引用或希望保持 Markdown 文件完全纯净（无额外元数据）的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


