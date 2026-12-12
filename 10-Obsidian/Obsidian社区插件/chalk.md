---
uid: 1796981846660000
title: "Obsidian 插件：Chalk"
tags: ["学术与科研", "图片与PDF", "编辑工具", "第三方工具集成", "obsidian插件"]
description: "按住 Option 键并点击即可选取 LaTeX 术语，轻松编写对齐的推导过程，还能通过 pandoc 将笔记导出为 PDF 或 beamer 幻灯片。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Chalk

> [!Note] 插件名片
> - 插件名称：Chalk
> - 插件作者：Roy Kisluk
> - 插件说明：按住 Option 键并点击即可选取 LaTeX 术语，轻松编写对齐的推导过程，还能通过 pandoc 将笔记导出为 PDF 或 beamer 幻灯片。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学术与科研', '图片与PDF', '编辑工具', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/roykisluk/Chalk)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?chalk)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/roykisluk/Chalk/master/README.md)



## 概述

Chalk 是一款专为数学写作与教学设计的 Obsidian 插件，核心在于简化 LaTeX 公式的输入与排版。它允许用户通过 Option+点击直接选取渲染后或源码中的特定数学项，无需手动复制粘贴；在推导过程中，按下 Enter 键即可自动将独立公式块转换为对齐的推导块，并智能处理对齐符号。此外，它支持将笔记一键导出为 PDF 或 Beamer 幻灯片，极大提升了从草稿到成品的效率。

典型场景包括制作习题集和课堂讲义。例如，在编写习题时，你可以直接粘贴题目截图，插件会自动添加“Solution:”标记，并在导出 PDF 时可选择是否隐藏答案，方便分发给学生。对于教学演示，你可以将笔记预设标记为“slides”，插件会识别标题层级自动生成 Beamer 幻灯片结构，甚至支持在 Excalidraw 绘图时直接插入 LaTeX 标签，实现图文混排的数学示意图。

相比通用 LaTeX 插件，Chalk 的特色在于其“所见即所得”的交互细节与对希伯来语（RTL）笔记的原生支持。它不仅能智能处理分数、根号等复杂结构的选取，还能在 Excalidraw 中集成激光笔和坐标轴工具，使数学绘图更直观。这种对教学流程的深度整合，使其成为数学教师或重度公式使用者的得力助手，而不仅仅是简单的公式编辑器。

需要注意的是，Chalk 仅限桌面端使用，且导出 PDF 功能依赖系统安装的 pandoc 和 LuaLaTeX 环境，需确保这些工具已正确配置。此外，它强依赖 Latex Suite 插件以启用片段功能。如果你主要在手机端使用 Obsidian，或者仅需简单的公式渲染而不涉及复杂的推导排版和 PDF 导出，这款插件可能并非必需，其功能对于纯文本笔记用户而言显得过于复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


