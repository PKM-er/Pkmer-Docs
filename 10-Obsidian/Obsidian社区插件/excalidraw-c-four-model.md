---
uid: 1796981851740000
title: "Obsidian 插件：Excalidraw C4 Model"
tags: ["图表与可视化", "白板", "第三方工具集成", "obsidian插件"]
description: "在 Excalidraw 画布中绘制 C4 模型图（包括人员、系统、容器、组件及其相互关系）。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Excalidraw C4 Model

> [!Note] 插件名片
> - 插件名称：Excalidraw C4 Model
> - 插件作者：dzoukr
> - 插件说明：在 Excalidraw 画布中绘制 C4 模型图（包括人员、系统、容器、组件及其相互关系）。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '白板', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/dzoukr/ExcalidrawC4ObsidianPlugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?excalidraw-c-four-model)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/dzoukr/ExcalidrawC4ObsidianPlugin/master/README.md)



## 概述

Excalidraw C4 Model 专为在 Obsidian 中绘制 C4 架构图设计，它将 C4 模型的标准层级——系统上下文、容器及组件——直接嵌入 Excalidraw 画布。核心功能在于提供标准化的图形元素与层级导航，允许用户通过缩放视角在不同抽象级别间无缝切换，从而在单一画布中完整呈现从宏观业务视角到微观技术细节的系统结构，无需在多个独立图表间来回跳转。

典型场景包括梳理微服务架构或记录遗留系统改造。例如，当你需要向非技术人员解释整体业务流向时，可停留在系统上下文层展示人员与外部系统交互；当深入探讨具体服务实现时，直接选中某个系统并按回车键即可“钻取”到其内部容器视图，此时外部依赖会保留在视野边缘作为背景，既保持了上下文关联，又聚焦于当前层级的组件细节。

相比通用绘图插件，该插件最大的特色是层级间的动态联动与智能布局。它支持跨层级的关系映射，下层组件间的连接会自动在上层生成对应的系统级箭头，确保架构逻辑的一致性。此外，它内置了丰富的 C4 标准图标，如数据库圆柱体、消息队列管道等，并允许为每个元素添加 Markdown 格式的备注和元数据，这些内容仅作为辅助信息存在，不会干扰最终的图表导出效果。

使用前需确保已安装 Excalidraw 插件，因为本插件依赖其渲染引擎。该插件专注于软件架构可视化，不支持代码级（Code Level）的详细类图绘制，也不适合用于绘制非软件领域的流程图或思维导图。如果你需要的是纯手绘风格的自由涂鸦，或者需要生成可执行代码的 UML 图，此插件可能无法满足需求，它更适用于需要严谨层级结构和标准化表达的架构文档场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


