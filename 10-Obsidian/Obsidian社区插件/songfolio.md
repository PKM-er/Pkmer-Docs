---
uid: 1796981886177000
title: "Obsidian 插件：Songfolio"
tags: ["多媒体", "样式与美化", "编辑工具", "obsidian插件"]
description: "在一个代码块里搞定吉他曲目的和弦、歌词、扫弦节奏和六线谱。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Songfolio

> [!Note] 插件名片
> - 插件名称：Songfolio
> - 插件作者：Pedro
> - 插件说明：在一个代码块里搞定吉他曲目的和弦、歌词、扫弦节奏和六线谱。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['多媒体', '样式与美化', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nastase/songfolio)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?songfolio)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nastase/songfolio/master/README.md)



## 概述

Songfolio 将吉他、尤克里里等乐器的歌曲渲染为包含和弦、歌词、扫弦模式和六线谱的完整乐谱。它只需一个 `songsheet` 代码块，即可从笔记属性自动生成页眉，展示和弦图与扫弦示意。核心功能包括让和弦精准对齐歌词、绘制带节奏的扫弦箭头、生成可点击切换指法的和弦图，以及支持 alphaTex 和纯 ASCII 两种六线谱格式，最终能导出排版整洁、不跨页的 PDF 乐谱。

典型场景如整理《Amazing Grace》时，可直接粘贴现有的纯文本和弦谱，插件自动识别和弦位置并渲染出带华尔兹扫弦模式的乐谱；或者在练习新曲时，利用内置的 Ultimate Guitar 导入器快速转换外部复制的歌曲，再通过点击和弦图切换更舒适的指法，无需手动调整格式。

相比同类插件，Songfolio 的特色在于对四种乐器（吉他、高/低 G 尤克里里、贝斯尤克里里、卡瓦基尼奥）的原生支持，每种乐器拥有独立的和弦库、调弦和六线谱规格。此外，它内置了基于 Bases 的歌曲库管理功能，支持模板创建和批量导入，且扫弦模式会严格校验拍号，确保节奏准确，这在其他简单渲染插件中较少见。

使用前需注意，PDF 导出功能仅支持桌面端，移动端虽可正常查看和编辑，但无法生成打印文件。该插件不适合需要复杂编曲、多声部混音或实时音频播放的用户，它专注于静态乐谱的可视化与打印。若你的需求仅是简单的和弦标记，而无扫弦、六线谱或多乐器切换需求，其功能可能略显冗余。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


