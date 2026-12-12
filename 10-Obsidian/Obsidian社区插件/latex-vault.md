---
uid: 1796981860826000
title: "Obsidian 插件：LaTeX Vault"
tags: ["学术与科研", "图表与可视化", "编辑工具", "obsidian插件"]
description: "利用本地 TeX 环境（TeX Live/MiKTeX）将 LaTeX 代码块（TikZ、pgfplots、矩阵、算法、代码列表、数学公式）渲染为 SVG。 - 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：LaTeX Vault

> [!Note] 插件名片
> - 插件名称：LaTeX Vault
> - 插件作者：Giulio Mapelli
> - 插件说明：利用本地 TeX 环境（TeX Live/MiKTeX）将 LaTeX 代码块（TikZ、pgfplots、矩阵、算法、代码列表、数学公式）渲染为 SVG。 - 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['学术与科研', '图表与可视化', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/godjeam/latex-vault)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?latex-vault)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/godjeam/latex-vault/master/README.md)



## 概述

LaTeX Vault 旨在解决 Obsidian 中复杂 LaTeX 代码块无法本地渲染的问题。它利用你电脑上的 MiKTeX 或 TeX Live 环境，将 ```latex-vault 代码块编译为 SVG 图像。无论是 TikZ 绘图、pgfplots 图表、矩阵、算法伪代码还是普通数学公式，都能直接显示在阅读模式和实时预览中，且支持任意已安装的 LaTeX 宏包，突破了在线渲染器的限制。

典型场景包括在笔记中插入复杂的电路原理图或量子态示意图。例如，你可以使用 circuitikz 绘制电子元件连接图，或用 forest 宏包生成清晰的树状结构图。对于需要展示算法逻辑的文档，你可以直接嵌入 algorithmic 环境生成的伪代码，确保格式精准且无需截图，保持文档的矢量清晰度。

相比常见的 TikZJax 等插件，LaTeX Vault 的核心优势在于“本地全量支持”。它不依赖网络或受限的在线引擎，因此能加载任何本地安装的宏包，如 nicematrix 或 listings。此外，它具备智能包裹功能，自动为裸 TikZ 命令添加环境，并针对深色模式提供色彩反转或浅色卡片等适配选项，确保在不同主题下阅读体验一致。

使用前需确保系统已正确安装 TeX Live 或 MiKTeX，并将相关二进制文件加入环境变量。该插件完全本地运行，无数据上传，但编译过程依赖本地计算资源，复杂图表可能稍慢。它不适合仅需要简单数学公式且未安装 TeX 环境的用户，也不支持移动端使用，仅限桌面端。若你追求极致的离线渲染与宏包自由度，它是理想选择；若只需基础公式展示，原生支持可能已足够。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


