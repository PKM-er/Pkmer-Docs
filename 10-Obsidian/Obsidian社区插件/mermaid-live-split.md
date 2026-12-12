---
uid: 1796981866177000
title: "Obsidian 插件：Mermaid Live Split"
tags: ["图表与可视化", "编辑工具", "界面优化", "obsidian插件"]
description: "在实时预览模式下，你可以调整面板大小，一边编辑 Mermaid 源码，一边查看实时图表预览。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Mermaid Live Split

> [!Note] 插件名片
> - 插件名称：Mermaid Live Split
> - 插件作者：zifiii
> - 插件说明：在实时预览模式下，你可以调整面板大小，一边编辑 Mermaid 源码，一边查看实时图表预览。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '编辑工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zify/obsidian-mermaid-live-split)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mermaid-live-split)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zify/obsidian-mermaid-live-split/master/README.md)



## 概述

Mermaid Live Split 专为解决 Obsidian 实时预览模式下 Mermaid 图表编辑体验割裂的问题而设计。它允许你在左侧直接编辑 Mermaid 源码，同时在右侧即时查看原生渲染的图表预览，无需在源码模式和阅读视图之间反复切换。这种分屏布局让你能直观地看到代码修改对图表产生的具体影响，极大提升了绘制流程图、时序图等复杂图表时的效率与准确性。

想象一下，当你正在编写一份包含复杂状态机的技术文档时，传统方式需要你频繁切换视图来确认节点连接是否正确。使用此插件后，你可以一边在左侧调整节点名称或连线逻辑，一边在右侧观察图表变化，输入停顿约 250 毫秒后预览即自动更新。若出现语法错误，预览区会直接显示报错信息，修正后图表随即恢复正常，整个过程流畅且直观，特别适合需要频繁调整图表结构的场景。

与仅支持静态预览或需要额外配置才能分屏的同类工具相比，该插件深度整合了 Obsidian 的原生渲染引擎，不打包独立的 Mermaid 运行时，从而保证了性能与兼容性。它支持中文输入、行号显示及 Tab 缩进，并允许用户通过拖动分隔条自由调整源码与预览区的比例，甚至支持键盘微调尺寸。此外，插件完全本地运行，不向外部服务发送任何笔记内容，确保了数据隐私安全。

需要注意的是，该插件仅支持桌面版 Obsidian，移动端暂未提供适配。它只处理顶层闭合的 Mermaid 围栏代码块，列表或引用中的嵌套代码块仍保持原有编辑行为。另外，你调整的窗口尺寸仅在当前视图有效，重新打开笔记后会恢复默认大小，不会写入笔记文件。如果你主要依赖移动端使用 Obsidian，或只需要简单的静态图表展示而不需要实时编辑反馈，这款插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


