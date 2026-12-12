---
uid: 1796981869379003
title: "Obsidian 插件：Nebula Chromatic"
tags: ["图表与可视化", "样式与美化", "图谱", "obsidian插件"]
description: "以旋转的文件夹轨道形式探索笔记链接，支持自定义颜色和渲染细节。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Nebula Chromatic

> [!Note] 插件名片
> - 插件名称：Nebula Chromatic
> - 插件作者：quinn
> - 插件说明：以旋转的文件夹轨道形式探索笔记链接，支持自定义颜色和渲染细节。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '样式与美化', '图谱', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/quinnj0nes/nebula-chromatic)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?nebula-team)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/quinnj0nes/nebula-chromatic/master/README.md)



## 概述

Nebula Chromatic 将 Markdown 笔记转化为倾斜文件夹轨道上的星点，通过线条连接笔记间的链接关系，帮助用户直观探索库内结构。核心功能是提供可交互的 3D 轨道视图，支持拖拽旋转、右键平移及滚轮缩放，让用户以空间视角审视笔记网络，而非仅依赖传统的列表或二维图谱。

典型场景如梳理大型知识库时，用户可快速定位特定文件夹下的笔记分布，通过悬停查看笔记名称或直接点击打开内容。例如，在整理项目文档时，观察不同文件夹轨道的疏密程度，能迅速发现孤立笔记或过度集中的主题，辅助进行内容重构或补充缺失链接。

相比同类插件，其特色在于提供多种预设配色方案（如极光、海洋等）并按文件夹交替着色，增强视觉区分度。此外，具备自适应链接细节功能，能根据帧率动态调整密集图中的连线绘制预算，确保流畅性。同时，初始旋转设置会尊重系统的减少动态效果偏好，提升无障碍体验。

使用前需注意，该视图基于 Canvas 2D 渲染，当视图隐藏时渲染会暂停以节省资源。它不适合需要实时编辑笔记或进行复杂批量操作的用户，因为主要功能是可视化浏览而非编辑。若库内链接极其复杂且硬件性能有限，建议关闭自动旋转或调整渲染细节，以避免帧率下降影响交互体验。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


