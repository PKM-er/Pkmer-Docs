---
uid: 1796981853957000
title: "Obsidian 插件：Graph Node Colors"
tags: ["图谱", "样式与美化", "界面优化", "obsidian插件"]
description: "选中多篇笔记，并将它们在图谱中的节点设为相同颜色。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Graph Node Colors

> [!Note] 插件名片
> - 插件名称：Graph Node Colors
> - 插件作者：shousi18
> - 插件说明：选中多篇笔记，并将它们在图谱中的节点设为相同颜色。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图谱', '样式与美化', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/shousi18/graph-node-colors)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?graph-node-colors)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/shousi18/graph-node-colors/master/README.md)



## 概述

Graph Node Colors 旨在解决 Obsidian 全局图谱中手动为多篇笔记设置相同颜色繁琐的问题。它允许用户通过搜索并勾选多篇笔记，一键创建共享颜色的原生图谱颜色组。插件提供简化的中文界面，支持在“未着色”列表中批量选择笔记，并直接指定颜色生成新的颜色组，从而快速实现图谱节点的视觉分类与整理。

典型场景包括项目文档的视觉归类。例如，你可以将“项目计划”和“会议纪要”两篇笔记勾选后赋予蓝色，使它们在全局图谱中呈现一致的视觉关联。若需管理局部图谱，只需聚焦特定图谱窗格并运行“当前局部图谱批量着色”，即可为局部视图中的节点独立设置颜色，且该设置仅随当前窗格保存，不影响全局配置。

相比同类插件，Graph Node Colors 深度集成 Obsidian 原生图谱机制，无需额外配置即可直接操作原生颜色组。它具备“已着色”视图，能清晰展示每篇笔记实际生效的颜色规则，支持编辑精确路径组、移除单篇笔记或定位原规则。此外，插件完全本地运行，不依赖网络，且颜色组数据直接写入 Vault 配置，即使停用插件，已设置的图谱颜色依然保留。

使用前需注意，插件依赖 Obsidian 原生图谱内部接口，版本升级后可能需要适配。它主要服务于批量着色和规则管理，不适合需要复杂动态逻辑或跨库同步的场景。对于仅包含少量笔记或偏好完全手动调整颜色的用户，该插件的批量功能可能显得冗余。此外，局部图谱的节点可见性仍受连接深度和筛选条件限制，插件仅负责颜色分配，不改变图谱拓扑结构。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


