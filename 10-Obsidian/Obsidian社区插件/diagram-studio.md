---
uid: 1796981850309001
title: "Obsidian 插件：Diagram Studio"
tags: ["图表与可视化", "编辑工具", "效率工具", "obsidian插件"]
description: "DBML 和 PlantUML 图表支持并排编辑与预览，还带诊断、自动保存、缩放和拖拽功能。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Diagram Studio

> [!Note] 插件名片
> - 插件名称：Diagram Studio
> - 插件作者：tjuliu
> - 插件说明：DBML 和 PlantUML 图表支持并排编辑与预览，还带诊断、自动保存、缩放和拖拽功能。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/eujuliu/obsidian-diagram-studio)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?diagram-studio)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/eujuliu/obsidian-diagram-studio/master/README.md)



## 概述

Diagram Studio 专为在 Obsidian 中高效处理数据库和流程图设计，核心功能是将 DBML 与 PlantUML 代码编辑和图形预览整合在同一界面。左侧为代码编辑器，右侧实时渲染对应的图表，这种分屏布局让你能即时看到代码修改后的视觉效果。插件支持自动保存、手动导出 SVG 或 PNG 格式，并内置了诊断面板，当代码出现语法错误时，你可以直接点击错误提示跳转到对应行进行修正，极大提升了图表维护的效率。

典型使用场景包括数据库架构设计和系统流程可视化。例如，当你需要记录数据库表结构时，可以直接编写 DBML 代码，插件会离线渲染出清晰的实体关系图，无需依赖外部服务；或者在梳理业务逻辑时，使用 PlantUML 绘制序列图或类图，通过拖拽和缩放功能仔细检查细节。对于移动端用户，插件提供了全屏切换按钮，方便在手机上快速查看或微调图表。

相比其他同类插件，Diagram Studio 的一大特色是 DBML 的离线渲染能力，它基于 xDBML 引擎，确保数据隐私且不依赖网络连接。同时，它提供了精细化的视图控制，包括缩放百分比、适应窗口、双击适配以及触摸手势支持。诊断面板不仅显示错误，还能折叠或最大化覆盖编辑器，这种交互设计让排错过程更加直观。此外，插件支持右键新建特定类型的图表文件，并自动识别 .dbml、.puml 等扩展名，使得文件管理更加规范。

需要注意的是，PlantUML 的渲染依赖官方服务器协议，虽然你可以在设置中配置自定义服务器以保护隐私，但相比 DBML 的完全离线，其网络依赖性稍强。如果你主要处理非数据库或非 UML 标准的图表，或者对完全离线环境有极端要求且不使用 DBML，该插件可能不是最佳选择。此外，插件目前未经过 Obsidian 官方人工审核，建议关注其更新动态。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


