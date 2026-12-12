---
uid: 1796981849017000
title: "Obsidian 插件：Data Vars"
tags: ["数据处理", "编辑工具", "效率工具", "obsidian插件"]
description: "在笔记中实时显示来自 JSON 数据文件的数值和公式，支持就地编辑，并能检查笔记中是否存在失效的引用。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Data Vars

> [!Note] 插件名片
> - 插件名称：Data Vars
> - 插件作者：Asaf Geva
> - 插件说明：在笔记中实时显示来自 JSON 数据文件的数值和公式，支持就地编辑，并能检查笔记中是否存在失效的引用。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['数据处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gevasaf/obsidian-data-vars)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?data-vars)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gevasaf/obsidian-data-vars/master/README.md)



## 概述

Data Vars 让笔记中的数字与外部 JSON 数据文件实时同步，核心功能是将数据值嵌入文档并支持直接编辑。通过简单的模板语法，你可以引用数据、执行计算，甚至修改源数据，确保文档内容始终反映最新数值，避免手动更新带来的滞后与错误。

典型场景包括产品规格文档旁挂配置文件，或设计文档关联游戏数据。例如，在定价表中，你可以直接引用基础价格并计算折扣后的最终费用；当源文件中的价格变动时，文档中的数字会自动刷新，无需人工核对或替换文本。

相比同类插件，Data Vars 支持强大的公式计算与列表遍历，能自动生成表格或列表。其内置的安全评估器仅允许读取数据和调用特定函数，禁止执行任意代码，保障了共享库的安全性。此外，它提供完整的错误检查机制，能识别失效引用、未定义变量及命名冲突，帮助维护数据一致性。

使用前需确保数据文件结构清晰，且公式语法正确。该插件不适合需要执行复杂逻辑、访问网络或修改非数据文件的需求。若你的文档仅展示静态文本，或数据更新频率极低且无需实时联动，则无需安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


