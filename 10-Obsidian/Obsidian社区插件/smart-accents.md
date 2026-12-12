---
uid: 1796981885986000
title: "Obsidian 插件：Smart Accents"
tags: ["文字处理", "编辑工具", "效率工具", "obsidian插件"]
description: "自动将带撇号的意大利语单词替换为正确的重音字母，同时保留 LaTeX 代码块、链接以及被截断的单词。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Smart Accents

> [!Note] 插件名片
> - 插件名称：Smart Accents
> - 插件作者：JOMI
> - 插件说明：自动将带撇号的意大利语单词替换为正确的重音字母，同时保留 LaTeX 代码块、链接以及被截断的单词。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文字处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jomitrix/smart-accents-obsidian-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?smart-accents)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jomitrix/smart-accents-obsidian-plugin/master/README.md)



## 概述

Smart Accents 专为意大利语写作设计，自动将输入时使用的撇号重音（如 `perche'`）转换为标准的意大利语重音字符（如 `perché`）。它不仅能处理常规的重音替换，还能智能区分连词所需的锐重音（`é`）和名词所需的钝重音（`à`），并自动纠正常见的拼写错误，例如将误写的 `perchè` 修正为 `perché`。

对于使用美式或国际键盘布局的意大利语使用者，该插件能显著提升输入效率。例如，在撰写笔记时输入 `citta'` 会直接变为 `città`；在记录逻辑关系时，输入 `poiche'` 会自动转为 `poiché`。此外，它还能保留原始大小写，确保 `Perche'` 正确转换为 `Perché`，无需手动查找或切换键盘布局。

与简单的文本替换工具不同，Smart Accents 具备上下文感知能力，能精准保护不应被修改的内容。它会自动跳过 LaTeX 数学公式、代码块、Obsidian 内部链接及外部 URL，避免破坏笔记结构。同时，它严格遵循意大利语语法，不会误改合法的缩略词（如 `un'amica`）或必须保留撇号的截断词（如 `po'`、`va'`），确保语言规范性。

该插件适用于桌面和移动端，但主要服务于以意大利语为主要记录语言的用户。如果你主要使用英语或其他语言，或者笔记中极少涉及意大利语重音，此插件可能显得多余。此外，虽然它保护了代码和链接，但如果你习惯在纯文本环境中手动处理重音，或不需要自动纠正锐重音与钝重音的细微差别，可能无需安装。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


