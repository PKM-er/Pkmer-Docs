---
uid: 1796981869442003
title: "Obsidian 插件：Nested Column Lists"
tags: ["样式与美化", "界面优化", "文字处理", "obsidian插件"]
description: "将连续的 {col} 列表项排列在自适应列中。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Nested Column Lists

> [!Note] 插件名片
> - 插件名称：Nested Column Lists
> - 插件作者：Eba
> - 插件说明：将连续的 {col} 列表项排列在自适应列中。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['样式与美化', '界面优化', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ebawak-fekede/obsidian-list-nested-tables)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?nested-column-lists)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ebawak-fekede/obsidian-list-nested-tables/master/README.md)



## 概述

Nested Column Lists 将普通的 Markdown 列表项转化为响应式的多栏网格布局，解决在笔记中罗列同类信息时版面拥挤、对比困难的问题。它通过识别列表中特定的 `{col}` 标记，将连续的兄弟节点自动排列成整齐的列，同时保持源文件为标准的 Markdown 格式，无需手动调整复杂的表格结构。

典型场景如整理园艺计划或项目分类：当你需要在“种植区”下同时展示“香草”、“花卉”和“蔬菜”三个子项及其具体说明时，该插件能将它们并排显示。这不仅让信息一目了然，还允许你在阅读视图或实时预览中直接点击单元格进行编辑，修改后按回车即可保存，无需跳出当前视图去调整源码。

相比传统的表格插件，其最大特色在于“非侵入性”与“响应式”。它不改变 Markdown 的列表本质，仅改变视觉呈现；且能根据窗口宽度自动调整列数，在移动端自动折叠为单列。此外，它支持通过箭头图标折叠或展开嵌套子项，且折叠操作不会修改底层文件，非常适合需要频繁查看不同层级细节的场景。

需要注意的是，该插件目前处于实验阶段，尚未经过 Obsidian 官方全面验证。它要求列表项之间不能有空行，且标记必须严格位于列表项文本开头。由于编辑器与阅读视图的渲染可能存在差异，建议在重要笔记副本上先行测试。如果你需要处理复杂的嵌套表格、多段落单元格或与其他插件深度交互，该插件可能无法满足需求，不适合对稳定性要求极高的生产环境。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


