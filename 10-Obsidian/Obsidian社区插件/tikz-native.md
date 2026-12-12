---
uid: 1796981888410000
title: "Obsidian 插件：TikZ Native"
tags: ["图表与可视化", "学术与科研", "图片与PDF", "obsidian插件"]
description: "使用本地 LaTeX 渲染 TikZ，自动发现 PDF转 SVG 转换器并支持回退机制。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TikZ Native

> [!Note] 插件名片
> - 插件名称：TikZ Native
> - 插件作者：Oulin Yang
> - 插件说明：使用本地 LaTeX 渲染 TikZ，自动发现 PDF转 SVG 转换器并支持回退机制。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['图表与可视化', '学术与科研', '图片与PDF', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/oulin-yang/obsidian-tikz-native)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tikz-native)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/oulin-yang/obsidian-tikz-native/master/README.md)



## 概述

TikZ Native 允许在 Obsidian 桌面端直接渲染 TikZ 代码块，将其转换为 SVG 图像。它依赖你本地安装的 LaTeX 环境进行编译，无需依赖在线服务。插件支持标准的 `tikz` 代码块格式，兼容完整的 LaTeX 文档片段，并能自动发现系统中的 PDF 转 SVG 转换工具。如果自动检测失败，你也可以在设置中手动指定可执行文件路径，确保图表能够稳定生成。

假设你在撰写数学笔记或技术文档，需要展示复杂的几何图形或流程图。只需在笔记中插入包含 TikZ 代码的块，插件便会利用本地引擎即时渲染出矢量图。例如，你可以绘制带有数学公式的坐标轴曲线，或构建复杂的网络拓扑图。由于生成的是 SVG 格式，图表不仅清晰度高，还能完美适应 Obsidian 的深色模式，无需重新编译即可随主题切换而改变颜色，保持阅读体验的一致性。

与依赖云端渲染或浏览器扩展的方案不同，TikZ Native 完全在本地运行，不发送任何网络请求或遥测数据，极大保护了隐私。它支持 LuaLaTeX、XeLaTeX 和 pdfLaTeX 等多种编译器，允许通过指令在代码块内灵活指定编译器。此外，插件界面支持中英文切换，方便中文用户配置。对于需要离线操作的用户，只要本地 TeX 发行版配置得当，即可在无网环境下正常编译图表。

需要注意的是，本地编译功能默认关闭，且仅在信任笔记内容的库中建议开启，因为 LaTeX 引擎拥有用户权限，可能访问库外文件。该插件要求必须安装本地 TeX 发行版及相应的 PDF 转 SVG 工具（如 MuPDF 或 Poppler），若缺少这些依赖，插件无法工作。它不适合那些希望零配置、完全依赖云端服务渲染图表，或不具备本地 LaTeX 环境安装能力的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


