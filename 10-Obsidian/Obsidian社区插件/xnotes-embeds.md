---
uid: 1796981896574005
title: "Obsidian 插件：Xnotes Embeds"
tags: ["第三方工具集成", "模板与链接处理", "效率工具", "obsidian插件"]
description: "读取 Xnotes 笔记本，并嵌入或引用其中的页面。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Xnotes Embeds

> [!Note] 插件名片
> - 插件名称：Xnotes Embeds
> - 插件作者：Jeany
> - 插件说明：读取 Xnotes 笔记本，并嵌入或引用其中的页面。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jeany-b/obsidian-xnotes-embeds)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?xnotes-embeds)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jeany-b/obsidian-xnotes-embeds/master/README.md)



## 概述

Xnotes Embeds 允许在 Obsidian 中直接读取并渲染 Xnotes 笔记本文件。它支持以只读模式打开 `.xnote` 文件，让你无需切换应用即可查看手写笔记。核心功能包括嵌入完整页面、自动裁剪可见内容区域，或手动指定坐标裁剪特定部分。插件会将引用保存为 Markdown 格式，方便在笔记中通过链接和预览快速访问原始手写内容，实现数字笔记与手写笔记的无缝整合。

典型场景包括在 Markdown 笔记中引用 Xnotes 中的手写公式或图表。例如，你可以使用 `![[notes/notebook.xnote#page=2&crop=auto]]` 嵌入第二页并自动适配内容大小，或者通过 `width` 和 `align` 参数调整预览宽度和对齐方式。若需更精细的控制，可使用代码块指定具体的裁剪坐标，将手写内容精准嵌入到文档的特定位置，保持视觉整洁。

相比其他仅支持文本或图片的插件，Xnotes Embeds 的特色在于对 Xnotes 专有格式的本地化解析与渲染。它保留了纸张颜色、模板和笔迹平滑效果，并提供了强大的引用修复机制。当引用的页面发生变化或丢失时，插件提供直观的控制选项，允许重新选择页面、更新裁剪区域或恢复完整页面预览，确保笔记链接的长期有效性。此外，它支持导出 SVG 快照，便于在 Canvas 或其他应用中复用。

需要注意的是，该插件目前仅支持分页的 `.xnote` 笔记本，对无限画布、复杂变换及注释 PDF 的支持有限。界面控制标签目前为西班牙语，可能需要适应。插件在 macOS 上经过验证，Android 测试尚待进行。如果你主要使用无限画布功能或依赖复杂的 PDF 注释，此插件可能无法满足需求。建议先备份重要数据，并确认你的笔记本格式符合 v1 清单规范，以确保最佳兼容性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


