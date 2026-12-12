---
uid: 1796981891716000
title: "Obsidian 插件：TrustDiagram"
tags: ["图表与可视化", "编辑工具", "编程与脚本", "obsidian插件"]
description: "架构图即代码：渲染并编辑 trustdiagram 代码块，并与模型进行校验。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TrustDiagram

> [!Note] 插件名片
> - 插件名称：TrustDiagram
> - 插件作者：Blooo
> - 插件说明：架构图即代码：渲染并编辑 trustdiagram 代码块，并与模型进行校验。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '编辑工具', '编程与脚本', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/blooo-io/trustdiagram)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?trustdiagram)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/blooo-io/trustdiagram/master/README.md)



## 概述

TrustDiagram 将架构图转化为可验证的代码，核心在于确保图表内容与数据模型严格一致。它通过解析 YAML 代码块生成图形，并在渲染前对每个元素和连接进行严格校验。只有当模型中明确声明了组件及其关系时，它们才会出现在图中；任何未定义的“想象”内容都会被直接拒绝。这种机制让架构图从主观的“承诺”转变为客观的“证据”，确保所见即所得，彻底消除因手动绘图导致的过时或错误信息。

典型场景适用于需要频繁更新且对准确性要求极高的系统文档。例如，在微服务架构演进中，当某个服务被重命名或替换时，只需修改代码中的模型定义，图表便会自动更新并验证连接的有效性，避免箭头指向已废弃的系统。另一个场景是 CI/CD 流水线可视化，通过代码定义各个阶段和依赖关系，确保团队看到的流程图与实际的执行逻辑完全同步，无需人工反复核对截图。

相比 Draw.io 或 Excalidraw 等通用绘图工具，TrustDiagram 的最大特色是“验证优先”。它内置了语义规则检查，能自动识别箭头未连接声明元素、ID 重复或层级缺失等错误，并指出具体行号。此外，它将“语义”与“布局”分离，鼠标拖拽仅改变位置而不影响逻辑定义。这种设计使得图表不仅适合人类阅读，也易于被 LLM 解析和生成，且支持在 Obsidian、Confluence 和命令行中保持完全一致的渲染效果。

使用前需注意，该插件为闭源软件，且目前仅支持桌面端 Obsidian。它不适合需要自由手绘、艺术化排版或频繁非结构化协作的场景。如果你希望快速绘制草图而不关心逻辑严谨性，或者需要完全离线且开源的解决方案，这可能不是最佳选择。此外，插件会在笔记中创建 `_trustdiagram` 文件夹用于存放导出文件和状态报告，请确保你有权限写入该目录。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


