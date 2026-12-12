---
uid: 1796981869414000
title: "Obsidian 插件：Nebula Graph"
tags: ["图表与可视化", "图谱", "搜索与排序", "界面优化", "obsidian插件"]
description: "一款快速、由 GPU 渲染的仓库图谱，节点会发光，支持实时布局、聚焦和搜索。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Nebula Graph

> [!Note] 插件名片
> - 插件名称：Nebula Graph
> - 插件作者：scoot
> - 插件说明：一款快速、由 GPU 渲染的仓库图谱，节点会发光，支持实时布局、聚焦和搜索。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '图谱', '搜索与排序', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/scott-duby/nebula-graph)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?nebula-graph)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/scott-duby/nebula-graph/master/README.md)



## 概述

Nebula Graph 是一款基于 GPU 渲染的 Obsidian 图谱插件，旨在解决大型库在展示笔记关系时的卡顿问题。它利用 WebGL2 技术，将笔记呈现为深空背景中发光的星点，并通过 Web Worker 处理布局计算，确保即使拥有数千篇笔记也能流畅运行。其核心亮点是“星座”功能，能自动识别相互链接紧密的笔记簇，并以其核心笔记命名，帮助你直观地把握知识结构的聚类情况。

想象一下，当你面对一个包含数千篇笔记的庞大库时，Nebula Graph 能在一两秒内完成布局。例如，你可以快速跳转到某个特定的“星座”来聚焦某个主题集群；或者在整理笔记时，通过拖拽固定关键节点的位置，这些固定状态会随重命名保留，并在下次打开时精准复原，让你无需重新调整布局即可继续工作。

相比传统图谱，Nebula Graph 提供了更丰富的视觉控制和交互体验。它支持 Force、Clustered 和 Radial 三种布局模式，并允许你自定义颜色分组，按文件夹或星座着色。此外，它还具备独特的 2.5D 透视效果和动态运动模式，如旋转或轨道运动，甚至在你闲置时会自动进行星座巡览，绘制星图并闪烁星光，将枯燥的图谱浏览转化为一种沉浸式的视觉体验。

需要注意的是，该插件需要设备支持 WebGL2，且目前尚未进入社区插件目录，需手动安装。它完全在本地运行，不发送任何网络请求，隐私安全。然而，如果你主要依赖简单的线性浏览，或者对 3D 视觉效果不感兴趣，其复杂的设置和动态效果可能显得多余。此外，虽然布局稳定后几乎不消耗资源，但开启运动或闲置巡览时会以 30 FPS 重绘，对极低功耗设备可能有一定影响。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


