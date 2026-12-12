---
uid: 1796981845183003
title: "Obsidian 插件：AutoTitle"
tags: ["自动化与AI", "第三方工具集成", "文字处理", "obsidian插件"]
description: "使用 OpenAI 模型自动为你的笔记生成标题。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AutoTitle

> [!Note] 插件名片
> - 插件名称：AutoTitle
> - 插件作者：zaharenok
> - 插件说明：使用 OpenAI 模型自动为你的笔记生成标题。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zaharenok/autotitle_obsidian_plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?autotitle)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zaharenok/autotitle_obsidian_plugin/master/README.md)



## 概述

AutoTitle 是一款利用 OpenAI 模型自动为 Obsidian 笔记生成标题的插件。它通过读取笔记正文内容，智能提炼出简洁且具描述性的标题，解决手动命名繁琐或标题缺乏信息量的痛点。该插件支持多种触发方式，包括手动快捷键、半自动（输入暂停后提示）和全自动（输入暂停后直接生成），让你无需中断写作流程即可优化笔记结构。

典型使用场景包括快速记录灵感或会议笔记时，内容已写完但标题仍为默认日期或空白，此时 AutoTitle 能迅速补全一个概括性标题。另一个场景是整理大量碎片化笔记，通过批量或半自动模式为旧笔记重新命名，使其在文件列表中更易于检索和分类，提升知识库的整体可读性。

相比同类插件，AutoTitle 的特色在于高度的可定制性和智能处理机制。它不仅支持自动检测或手动指定标题语言，还允许用户调整生成创意度、最小内容长度、超时时间及标题最大长度等参数。此外，插件具备智能替换现有标题的能力，并提供工具来修复重复标题问题，确保库内标题的唯一性和准确性，这在其他简单生成器中较少见。

使用前需注意，该插件依赖 OpenAI API，你需要自行申请并配置 API Key，这意味着可能会产生额外的 API 调用费用，且生成速度受网络状况影响。它不适合对隐私极度敏感、无法接受数据发送至第三方服务器的用户，也不适合笔记内容极短（低于设定最小长度）或完全依赖本地离线模型的场景。若你的需求是完全离线且零成本的标题生成，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


