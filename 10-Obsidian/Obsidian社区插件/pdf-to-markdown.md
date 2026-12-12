---
uid: 1796981877126000
title: "Obsidian 插件：PDF to Markdown"
tags: ["图片与PDF", "文件管理", "效率工具", "obsidian插件"]
description: "用 PyMuPDF 在本地把仓库里的 PDF 转成 Markdown 笔记，并把原文件归档到 resources 文件夹。需要安装 uv。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PDF to Markdown

> [!Note] 插件名片
> - 插件名称：PDF to Markdown
> - 插件作者：Benjamin
> - 插件说明：用 PyMuPDF 在本地把仓库里的 PDF 转成 Markdown 笔记，并把原文件归档到 resources 文件夹。需要安装 uv。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/thegoldenmule/obsidian-pdf-to-markdown)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pdf-to-markdown)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/thegoldenmule/obsidian-pdf-to-markdown/master/README.md)



## 概述

PDF to Markdown 是一款专为 Obsidian 桌面端设计的本地转换工具，核心功能是将仓库内的 PDF 文件自动转化为 Markdown 笔记。它利用 PyMuPDF 在本地执行解析，无需上传数据至云端，确保隐私安全。转换完成后，插件会自动将原始 PDF 归档至指定的资源文件夹，并在原位置生成一篇包含来源属性及反向链接的新笔记，实现文档与笔记的结构化关联。

典型使用场景包括日常文献管理与批量资料整理。例如，当你将一篇学术论文 PDF 拖入 Obsidian 时，插件会等待文件写入完毕，随即生成对应的 Markdown 笔记，方便你直接进行双链引用和批注；或者在整理大量电子书时，你可以使用“转换所有未关联笔记的 PDF”功能，一次性将堆积的 PDF 转化为可编辑的文本格式，极大提升知识管理的效率。

相比其他同类插件，该工具的最大特色在于完全离线运行且依赖管理透明。它通过 uv 工具链自动处理 Python 环境，用户只需点击“检查设置”即可下载依赖，无需手动配置 Python 环境。此外，插件支持 OCR 功能（需额外下载依赖），能处理扫描版 PDF，且转换脚本独立存在，也可脱离 Obsidian 单独使用，提供了更高的灵活性。

使用前需注意，该插件仅支持 macOS、Windows 和 Linux 桌面端，移动端无法使用。你需要预先安装 uv 工具，并在首次使用前点击“下载依赖”以获取约 100MB 的转换库。它不适合需要实时云端同步 PDF 原文的场景，也不适合对转换速度有极致要求的大文件高频处理，因为每次转换都涉及本地 Python 进程的启动。若你主要处理移动端笔记或仅需简单预览 PDF 而不需编辑文本，此插件并非必要。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


