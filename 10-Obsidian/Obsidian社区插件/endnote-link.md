---
uid: 1796981851524000
title: "Obsidian 插件：Endnote link"
tags: ["第三方工具集成", "学术与科研", "图片与PDF", "效率工具", "obsidian插件"]
description: "将 EndNote 中保存的 PDF 高亮内容导入到简洁的文献笔记中，同时保留你的个人笔记。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Endnote link

> [!Note] 插件名片
> - 插件名称：Endnote link
> - 插件作者：Tenny
> - 插件说明：将 EndNote 中保存的 PDF 高亮内容导入到简洁的文献笔记中，同时保留你的个人笔记。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '学术与科研', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tianyiwang31/endnote-link)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?endnote-link)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tianyiwang31/endnote-link/master/README.md)



## 概述

Endnote link 将本地 EndNote 文献库中已保存的 PDF 高亮导入 Obsidian，生成包含作者、期刊、DOI 及高亮文本的文献笔记。它严格保留你在笔记中手动添加的个人内容，确保文献元数据与你的思考记录共存于同一文件，实现从文献管理到知识整理的无缝衔接。

典型场景包括：在 EndNote 中阅读 PDF 并高亮关键段落，保存后通过插件同步至 Obsidian，随后在生成的笔记下方“我的笔记”区域撰写综述或批判性思考；或者定期执行全量同步，批量将多篇文献的高亮内容转化为结构化的文献卡片，便于后续检索与引用。

该插件的核心特色在于其同步机制：它仅替换“我的笔记”标题上方的生成内容，而完整保留标题下方的所有手写内容，避免数据丢失。此外，它采用纯本地运行模式，不联网、不上传数据，且文件名直接采用文章标题，去除了 EndNote 内部编号，使笔记库更加整洁易读。

使用前需注意，该插件目前为预发布版本，仅支持桌面端，且依赖用户自行安装 Python 3.9+ 及 pdfannots2json 工具。它无法处理扫描件、绘图或纯便签注释，仅提取高亮文本。若你依赖 EndNote 在线功能、移动端同步，或期望插件自动管理外部工具，则不适合使用。此外，移动文献库或笔记时需小心维护映射关系，以防同步时生成重复笔记。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


