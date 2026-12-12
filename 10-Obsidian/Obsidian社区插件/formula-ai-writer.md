---
uid: 1796981852826002
title: "Obsidian 插件：Formula AI Writer"
tags: ["自动化与AI", "学术与科研", "编辑工具", "obsidian插件"]
description: "把公式名一键转成可直接粘贴的 LaTeX，支持行内 $...$ 或块级 $$...$$ 格式，并自动插入到光标处。 - 本插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Formula AI Writer

> [!Note] 插件名片
> - 插件名称：Formula AI Writer
> - 插件作者：peter li
> - 插件说明：把公式名一键转成可直接粘贴的 LaTeX，支持行内 $...$ 或块级 $$...$$ 格式，并自动插入到光标处。 - 本插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '学术与科研', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lidaxiong-eng/obsidian-formula-ai-writer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?formula-ai-writer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lidaxiong-eng/obsidian-formula-ai-writer/master/README.md)



## 概述

Formula AI Writer 旨在解决在 Obsidian 中手动编写 LaTeX 公式繁琐且易出错的问题。其核心功能允许用户通过自然语言输入公式名称，例如输入“二次方程”或“贝叶斯定理”，插件便会调用 AI 模型生成对应的标准 LaTeX 代码。生成的公式支持行内 `$...$` 和独立块级 `$$...$$` 两种格式，并可直接插入到当前光标位置或复制到剪贴板，极大提升了数学笔记的录入效率。

典型使用场景包括快速构建数学推导笔记或整理学术文献。例如，当你需要记录物理定律时，只需输入“麦克斯韦方程组”，插件即可生成复杂的矢量场公式；或者在撰写统计报告时，选中笔记中已有的“正态分布”文字，执行转换命令，即可将其瞬间替换为规范的数学表达式，无需离开编辑界面去外部网站查找代码。

相比同类插件，该工具的一大特色是兼容任何 OpenAI 格式的 API 端点。这意味着你不仅可以使用 OpenAI，还能灵活接入 DeepSeek、智谱、通义千问或本地运行的 Ollama 等服务，拥有极高的自由度。此外，它提供了“选中文字转公式”的功能，允许直接对笔记中已有的文本进行操作，而非仅限于在弹窗中重新输入，这种工作流更贴合实际写作习惯。

使用前需注意，必须在 Obsidian 设置中开启“TeX math”或“数学语法支持”，否则生成的代码只会显示为原始文本。另外，该插件会将你输入的公式名称发送至你配置的第三方 API，API密钥以明文形式存储在本地配置文件中。如果你极度关注数据隐私，建议使用 Ollama 等本地部署的模型端点，以确保数据不离开你的设备。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


