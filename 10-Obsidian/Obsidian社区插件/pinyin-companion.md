---
uid: 1796981877484000
title: "Obsidian 插件：Pinyin Companion"
tags: ["文字处理", "学习与教育", "编辑工具", "obsidian插件"]
description: "在中文词语和短语后添加带声调的拼音，利用汉字来选取并校正拼音。支持离线使用。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Pinyin Companion

> [!Note] 插件名片
> - 插件名称：Pinyin Companion
> - 插件作者：katananananna
> - 插件说明：在中文词语和短语后添加带声调的拼音，利用汉字来选取并校正拼音。支持离线使用。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文字处理', '学习与教育', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/katananananna/pinyin-companion)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pinyin-companion)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/katananananna/pinyin-companion/master/README.md)



## 概述

Pinyin Companion 专为撰写中文演讲稿和学习笔记的用户设计，核心功能是自动为汉字添加带声调的拼音。它直接以汉字为准，将输入的无声调或错误拼音转换为标准格式，支持简繁体中文，且不会修改原始汉字。该插件完全离线运行，内置发音数据，无需网络连接、API 密钥或依赖 AI 服务，确保数据隐私与处理速度。

典型场景包括快速标注演讲文稿或修正学习笔记。例如，输入“局限於 ju xian yu”后，插件会自动将其转换为“局限於 jú xiàn yú”；若输入了拼写错误如“xueix”，它也能智能识别并建议修正为“xué xí”。此外，当遇到多音字或声调冲突时，插件会弹出选项供用户确认，确保注音准确无误，无需手动查找字典。

相比其他同类工具，Pinyin Companion 的最大特色在于其“汉字为准”的匹配机制和极高的容错性。它能识别多种拼音输入格式，包括声调数字、v 代替 ü 等，并自动处理 Markdown 代码块、链接中的干扰项。其自动模式非常智能，仅在拼音与前方汉字完全匹配时触发，避免了误改普通英文笔记，同时支持在输入过程中实时修正拼写错误，极大提升了写作效率。

使用前需注意，该插件主要服务于拼音注音，不适合需要复杂排版或自动翻译的需求。若你希望保留纯英文注释或不想让插件自动干预文本，建议在设置中开启“仅在括号内转换”选项。此外，插件不会处理非拼音类的括号内容（如 Markdown 链接），且对于极短的拼音（四个字母以内）不会自动纠错，需手动确认。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


