---
uid: 1796981851625002
title: "Obsidian 插件：EpXsC Syntax"
tags: ["编程与脚本", "文字处理", "样式与美化", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：EpXsC Syntax

> [!Note] 插件名片
> - 插件名称：EpXsC Syntax
> - 插件作者：白崎凌泷_Shir0Tak1na
> - 插件说明：
> - 插件分类：['编程与脚本', '文字处理', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/shir0tak1na/EpXsC-Syntax)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?epxsc-syntax)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/shir0tak1na/EpXsC-Syntax/master/README.md)



## 概述

EpXsC Syntax 专为虚构语言“述无空语”（EpXsC）提供代码块支持，核心功能包括语法高亮、悬停释义及自动检查。它针对 `EpXsC`、`EpXsT` 和 `EpXsG` 三种围栏代码块进行渲染，自动从笔记库中的词典文件读取词性、含义及缩写信息。若本地词典缺失，插件会回退使用内置快照，确保基础功能可用，无需手动配置复杂的路径即可享受标准化的视觉呈现与语义辅助。

典型场景适用于小说创作或语言学实验。例如，在编写魔法咒语时，使用 `EpXsC` 块可实时高亮关键词并检查括号匹配、子句顺序等语法错误；在整理双语对照资料时，`EpXsT` 块能自动识别源语言与翻译行，支持多语言标签，并直观展示未翻译内容，帮助作者快速定位缺失的译文。

相比通用代码高亮插件，其特色在于深度集成笔记库数据，悬停即可显示词性释义，且具备专门的 Lint 检查能力，能检测单位兼容性与轴数等特定语法规则。此外，它提供可选的本地模型翻译辅助，可调用 OpenAI 兼容端点生成参考译文，但默认关闭，且模型输出仅作为参考，不会直接写入 Markdown 文件，保证了数据的安全性。

使用前需注意，该插件仅服务于特定虚构语言，不适用于真实世界编程语言。若笔记库结构特殊，需修改源码配置路径并重新构建。插件本身不发起网络请求，也不修改笔记内容，但启用翻译功能时需自行配置本地端点，且 API 密钥存储于插件设置文件中，建议使用低权限令牌。对于超过 51 行的代码块，为保性能将跳过高亮，仅保留纯文本样式。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


