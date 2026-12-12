---
uid: 1796981844535001
title: "Obsidian 插件：Archslate"
tags: ["图表与可视化", "编辑工具", "效率工具", "obsidian插件"]
description: "只需几行文字或点点鼠标，就能画出系统设计图，还能保存版本、查看改动。每张图本质上就是一篇 Markdown 笔记，里面嵌着一个代码块。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Archslate

> [!Note] 插件名片
> - 插件名称：Archslate
> - 插件作者：Wilson Neto
> - 插件说明：只需几行文字或点点鼠标，就能画出系统设计图，还能保存版本、查看改动。每张图本质上就是一篇 Markdown 笔记，里面嵌着一个代码块。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/wilsonneto-swe/archslate-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?archslate)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/wilsonneto-swe/archslate-obsidian/master/README.md)



## 概述

Archslate 专为系统设计而生，它将架构图转化为可读的文本代码块，让你能通过打字或点击画布来同步编辑。核心功能在于“文本即图形”，输入几行简洁指令即可生成组件与连接，布局自动完成。这种设计不仅让图表易于版本控制，还确保了每一张图都是标准的 Markdown 笔记，方便在 Obsidian 中搜索、链接和同步，彻底解决了传统绘图工具难以追溯修改历史的痛点。

典型场景包括绘制电商订单流程或微服务架构。例如，你可以快速定义 API 网关、数据库和消息队列，并用箭头标明请求或事件流向。当需要展示“下单”这一具体业务流时，只需定义 flow 步骤，选中后系统会自动高亮路径并编号，其余部分变暗，便于向团队清晰讲解数据流转逻辑。此外，你还能在图表下方直接补充需求说明或权衡分析，所有信息集中在同一份笔记中。

相比 Mermaid 或 Excalidraw，Archslate 的独特优势在于内置的版本管理与可视化差异对比。每次保存版本后，Changes 视图会用绿色、红色和橙色直观展示新增、删除及变更的组件，甚至能显示具体变化（如“从 x3 扩容”）。它支持 22 种系统组件和三种连接类型，并允许通过 xN 表示副本数量。此外，它支持从 AI 代理生成图表，且能在浏览器中独立运行，无需担心数据离开本地。

需要注意的是，该插件专注于系统架构设计，不适合绘制自由手绘图或复杂的 UML 类图、ER 图等通用图表。如果你需要像 Excalidraw 那样随意涂鸦，或绘制非系统类的流程图，它可能不是最佳选择。另外，由于图表本质是代码块，过于复杂或布局混乱的文本可能导致画布拥挤，建议保持结构清晰。对于仅需静态展示且无需版本追踪的用户，其功能可能略显冗余。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


