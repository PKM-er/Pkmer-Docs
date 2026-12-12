---
uid: 1796981880153000
title: "Obsidian 插件：Quill"
tags: ["编辑工具", "自动化与AI", "文字处理", "移动端优化", "表格", "obsidian插件"]
description: "手写转文字：用笔、触控笔或 Apple Pencil 在笔记里写字画画，然后通过设备端 OCR 或 AI（Claude、OpenAI、Gemini 或本地模型）把墨迹转换成 Markdown（列表、表格、公式）。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Quill

> [!Note] 插件名片
> - 插件名称：Quill
> - 插件作者：semiquant
> - 插件说明：手写转文字：用笔、触控笔或 Apple Pencil 在笔记里写字画画，然后通过设备端 OCR 或 AI（Claude、OpenAI、Gemini 或本地模型）把墨迹转换成 Markdown（列表、表格、公式）。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '自动化与AI', '文字处理', '移动端优化', '表格', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/semiquant/obsidian-quill)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?quill)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/semiquant/obsidian-quill/master/README.md)



## 概述

Quill 允许你在 Obsidian 笔记中直接使用钢笔、触控笔或 Apple Pencil 进行手写和绘图，并将这些墨迹转换为结构化的 Markdown 文本。它支持识别列表、复选框、表格以及 LaTeX 数学公式，核心功能在于将非结构化的手写内容转化为可编辑、可搜索的数字文本，同时保留原有的视觉布局逻辑。

想象你在平板上用 Apple Pencil 快速记录会议要点，画了几个表格和待办事项，随后点击“转换”，Quill 就能将其变为整齐的 Markdown 列表和表格；或者在实验记录中手写了复杂的化学计量单位，插件能准确识别并保留 `µL` 或 `qPCR` 等专业术语，甚至能区分手写数字9 和字母 a，避免将“day 9”误读为“day a”。

与依赖云端 API 的同类插件不同，Quill 内置了基于 PaddleOCR 的本地离线模型，无需配置 API 密钥即可在设备端完成识别，保护隐私且无额外费用。它还能智能解析手写习惯，如将下划线自动转为标题，将圈选内容保留为文本，并将无法识别的乱码标记为 `[?]` 而非直接丢弃，确保信息不丢失。若需处理复杂数学公式，也可切换至 Claude、OpenAI 等云端模型或本地 AI 服务。

需要注意的是，内置本地模型目前仅支持英文文本识别，且对草书（cursive）的准确率低于印刷体，极潦草的手写可能识别效果不佳。此外，虽然支持通过 Claude Code 等本地 AI 应用增强能力，但这仅限桌面端使用，移动端需依赖内置模型或云端服务。如果你主要记录中文手写内容，或对数学公式有极高依赖且无法接受云端数据上传，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


