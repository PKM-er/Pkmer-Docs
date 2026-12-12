---
uid: 1796981871173000
title: "Obsidian 插件：Note Formatter"
tags: ["编辑工具", "文字处理", "图片与PDF", "效率工具", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note Formatter

> [!Note] 插件名片
> - 插件名称：Note Formatter
> - 插件作者：ikiwi
> - 插件说明：
> - 插件分类：['编辑工具', '文字处理', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/osymea-cloud/note-formatter-obsidian-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-formatter)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/osymea-cloud/note-formatter-obsidian-plugin/master/README.md)



## 概述

Note Formatter 旨在解决 Markdown 文档排版杂乱的问题，核心功能是通过单一命令实现文档的自动化整理。它不仅能对 H1 至 H4 级标题进行智能重编号，支持中文、阿拉伯数字等多种体系，还能根据设置自动补全代码块语言、合并多余空行、规范块引用格式以及管理水平分割线。此外，插件提供独立命令用于在指定位置批量插入空白行，或调用 AI 基于正文内容重新生成包含 Emoji、讨论主题及摘要的标题，生成后会自动执行整理操作，确保格式统一。

典型场景包括处理长篇笔记或技术文档。例如，当你完成一篇包含多级标题的文章后，只需运行“整理当前文档”，即可瞬间将混乱的标题序号调整为规范的层级结构，并清理因编辑产生的多余空行。另一个场景是利用 AI 功能优化标题，若你只写了正文内容，插件可自动为每个章节生成“Emoji+主题：摘要”形式的标题，既提升文档可读性，又节省手动撰写标题的时间。

相比同类插件，Note Formatter 的特色在于其高度可配置的标题编号系统与 AI 标题生成能力的结合。它支持多达 12 种编号体系，并允许用户自定义 AI 生成标题的提示词，支持 Claude、GPT、DeepSeek 等六大主流 AI 提供商。此外，插件具备“自动整理插入图片”功能，可在保存笔记时自动将新插入的图片移动至指定文件夹并重写链接，保持目录结构整洁，这一功能虽默认关闭，但极大提升了素材管理效率。

使用前需注意，AI 标题生成功能需要用户自行配置 API Key，且不同编号体系存在数值上限，超出后会自动回退为阿拉伯数字。该插件不适合需要复杂自定义脚本或实时协同编辑的场景，主要面向追求文档静态排版整洁的个人用户。若你主要依赖 Obsidian 的内置样式或仅需简单格式调整，此插件的丰富配置可能显得过于复杂，建议根据实际需求开启相应功能开关。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


