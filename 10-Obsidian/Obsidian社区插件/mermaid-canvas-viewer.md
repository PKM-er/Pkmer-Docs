---
uid: 1796981866020001
title: "Obsidian 插件：Mermaid Canvas Viewer"
tags: ["图表与可视化", "界面优化", "效率工具", "obsidian插件"]
description: "在带透明背景的沉浸式全屏画布中查看 Mermaid 和 Pele 图表，支持触控板友好的平移、带阻尼的捏合与滚轮缩放，以及双击切换视图。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Mermaid Canvas Viewer

> [!Note] 插件名片
> - 插件名称：Mermaid Canvas Viewer
> - 插件作者：chih
> - 插件说明：在带透明背景的沉浸式全屏画布中查看 Mermaid 和 Pele 图表，支持触控板友好的平移、带阻尼的捏合与滚轮缩放，以及双击切换视图。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/dchih/obsidian-mermaid-canvas-viewer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mermaid-canvas-viewer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/dchih/obsidian-mermaid-canvas-viewer/master/README.md)



## 概述

Mermaid Canvas Viewer 专为解决笔记本触控板用户查看图表时的交互痛点而设计。它提供完全不透明的全屏画布，彻底消除背景文字干扰，并针对触控板优化了手势物理反馈。核心功能包括平滑的双指惯性平移、带阻尼的锚点缩放，以及双击快速切换全屏模式，让复杂的 Mermaid 和 Pele 图表在放大缩小时依然保持矢量级清晰，不再出现模糊或失控的缩放现象。

典型使用场景包括在 macOS 笔记本上审阅大型流程图或 ER 图。当你需要仔细检查图表细节时，可以通过双指捏合精准放大特定区域，同时利用双指滑动流畅地移动视野，无需担心误触导致图表飞出屏幕。另一个场景是向他人演示笔记内容，全屏不透明背景能确保观众注意力完全集中在图表本身，避免被底层笔记内容分散视线，且退出全屏后笔记布局不受任何影响。

相比同类插件，该插件的最大特色是对 Obsidian 1.15 及 Pele 原生布局的兼容性。它不会修改笔记中图表的内联宽高样式，避免破坏原有排版，同时正确继承 Pele 的主题变量，确保全屏下的颜色与原生控件一致。此外，插件采用零依赖架构，自动根据系统语言切换中英文界面，并提供了可选的点状参考网格，帮助在复杂背景中定位坐标，这些细节使其在保持轻量级的同时提供了更专业的查看体验。

使用前需注意，该插件主要优化触控板交互，若你主要使用鼠标滚轮，需在设置中切换至“鼠标优先”模式以获得最佳体验。它不适合需要直接编辑图表内容的场景，因为全屏模式仅用于查看，无法修改源码。同时，虽然插件支持键盘快捷键，但主要交互逻辑仍围绕手势设计，纯键盘用户可能需要适应其特定的缩放和平移键位。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


