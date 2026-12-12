---
uid: 1796981860887000
title: "Obsidian 插件：Layer Base"
tags: ["表格", "数据处理", "数据分析", "obsidian插件"]
description: "自包含 .layer 文件中的多维表格：支持 16 种列类型、公式、关联及汇总。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Layer Base

> [!Note] 插件名片
> - 插件名称：Layer Base
> - 插件作者：CryObs
> - 插件说明：自包含 .layer 文件中的多维表格：支持 16 种列类型、公式、关联及汇总。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['表格', '数据处理', '数据分析', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/cryingobsidian-co/obsidian-layer-base)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?layer-base)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/cryingobsidian-co/obsidian-layer-base/master/README.md)



## 概述

Layer Base 将多维表格功能引入 Obsidian，通过自包含的 `.layer` 文件存储字段定义、记录及多种视图。它支持 16 种列类型，包括文本、日期、关联、查找、汇总及公式等，允许用户在表格或看板视图中直接编辑数据。该插件不依赖库的文件夹结构，数据以纯 JSON 格式存储，既保证了可读性与可 diff 性，也便于手动编辑和版本管理，让笔记库中的结构化数据管理变得独立且灵活。

典型场景包括项目管理与内容追踪。例如，你可以创建一个“项目看板”，将任务按状态分组，通过拖拽卡片更新进度，并利用公式列自动计算工时或状态标签。另一个例子是个人知识库管理，通过“笔记”列将表格行直接关联到具体笔记，利用“笔记属性”列读取或写入笔记的 frontmatter 元数据，实现结构化数据与非结构化笔记的双向链接。

相比其他数据库插件，Layer Base 的特色在于其强大的计算列交互能力。公式可以读取关联、查找或汇总列的计算结果，而关联列也能显示其他表格中计算列的最终值，确保数据一致性。此外，它支持可选的列脚注统计，如求和、平均值或日期范围，且仅在用户主动开启时生效。插件还内置了针对数据变更的撤销/重做功能，并提供了 MCP 服务器接口，允许 AI 助手通过结构化调用编辑表格，无需 Obsidian 保持运行。

使用前的注意事项是，该插件代码大部分由 AI 生成，若你介意使用 AI 辅助生成的代码，建议避免安装。此外，它不适合需要复杂权限管理或多人实时协作的场景，因为 `.layer` 文件是本地 JSON 文件。若你需要固定的唯一标识符，需注意自动编号列仅代表位置而非永久 ID，需通过公式构建固定 ID。最后，由于文件版本兼容性限制，旧版本插件无法打开新版本创建的文件，使用前请确保插件已更新至最新。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


