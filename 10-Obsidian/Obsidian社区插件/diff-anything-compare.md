---
uid: 1796981850432000
title: "Obsidian 插件：Diff Anything Compare"
tags: ["编辑工具", "第三方工具集成", "效率工具", "obsidian插件"]
description: "在 Mac 上的 Diff Anything 应用中，将当前打开的笔记与剪贴板里的文本进行对比。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Diff Anything Compare

> [!Note] 插件名片
> - 插件名称：Diff Anything Compare
> - 插件作者：martingryner
> - 插件说明：在 Mac 上的 Diff Anything 应用中，将当前打开的笔记与剪贴板里的文本进行对比。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编辑工具', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/martingryner/diff-anything-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?diff-anything-compare)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/martingryner/diff-anything-obsidian/master/README.md)



## 概述

Diff Anything Compare 专为 Mac 用户设计，核心功能是将当前正在编辑的 Obsidian 笔记与剪贴板中的文本进行即时对比。它通过调用 Mac 上的 Diff Anything 应用，在左侧显示笔记原文，右侧显示剪贴板内容，清晰列出每一处修改、新增或删除的行。这种侧边栏式的差异展示方式，让文本比对过程直观且高效，无需手动复制粘贴到网页工具中。

典型使用场景包括核对协作版本与检查草稿差异。例如，当同事通过邮件或聊天软件发送了修改后的文档时，你可以直接复制对方发来的文本，运行该命令，快速查看自己笔记与对方版本之间的具体改动。另一个常见场景是整理网络资料，将网页上复制的段落与本地草稿进行比对，确保在粘贴前准确识别出编辑过的内容，避免遗漏关键信息或引入错误。

相比其他纯文本对比插件，该工具的最大特色在于其深度整合了 Mac 原生的 Diff Anything 应用，提供了更专业的可视化对比体验。它完全在本地运行，通过系统链接直接传递数据，不经过任何网络传输，也没有遥测或 AI 介入，极大保障了隐私安全。此外，插件本身免费且无复杂设置，直接调用外部应用的能力使其在处理格式复杂的文本时，能利用 Diff Anything 自动识别 Markdown 或 YAML 等类型，比简单的字符比对更智能。

需要注意的是，该插件仅限 Mac 桌面端使用，Windows 或 Linux 用户无法运行。使用前必须从 Mac App Store 安装 Diff Anything 1.8 及以上版本，且每次对比都会计入该应用的每日免费次数限制（免费版每日 10 次）。单次文本大小不得超过 1 MB，若剪贴板为空或文本超长，命令会提示错误而非打开应用。因此，它不适合需要频繁大批量对比、或依赖非 Mac 环境工作的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


