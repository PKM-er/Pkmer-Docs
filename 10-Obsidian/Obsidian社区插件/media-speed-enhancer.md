---
uid: 1796981865633002
title: "Obsidian 插件：Media Speed Enhancer"
tags: ["多媒体", "界面优化", "效率工具", "obsidian插件"]
description: "为原生 HTML5 音频和视频播放器添加 10 秒快进、长按加速以及自定义倍速菜单。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Media Speed Enhancer

> [!Note] 插件名片
> - 插件名称：Media Speed Enhancer
> - 插件作者：liyifan
> - 插件说明：为原生 HTML5 音频和视频播放器添加 10 秒快进、长按加速以及自定义倍速菜单。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['多媒体', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/liyifan2004/obsidian-media-speed-enhancer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?media-speed-enhancer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/liyifan2004/obsidian-media-speed-enhancer/master/README.md)



## 概述

Media Speed Enhancer 专为解决 Obsidian 原生 HTML5 音频与视频播放器功能单一的问题而设计。它在保留原生界面布局的前提下，叠加了一层极简的增强工具栏，核心功能包括可配置的秒数跳转、按住即时倍速以及自定义倍速菜单。该插件不替换原生 UI，而是以最小侵入的方式提供当前倍速徽标显示、后退与前进按钮，以及可选的播放暂停控制，让媒体播放操作更加高效直观。

典型使用场景包括快速浏览会议录音或课程视频时，通过“按住倍速”功能瞬间切换至 2.0 倍速以加速理解，松开后自动恢复原速；或者在复习长视频时，利用可配置的跳转按钮（默认 5 秒，可设为 1-60 秒）快速跳过无关片段。此外，若笔记中嵌入了多个音频文件，开启“顺序播放”功能后，当前音频结束会自动播放同一笔记中的下一个，无需手动切换。

相比同类插件，Media Speed Enhancer 的特色在于其“全局倍速同步”能力，调整任意媒体的倍速时可同步至所有打开的媒体，保持听感一致。它还支持完全自定义的倍速列表（0.25×–4.0×），并允许用户通过命令面板绑定快捷键。插件提供了“最短时长过滤”选项，避免为短音效注入按钮造成界面杂乱，同时支持在设置中控制工具栏的自动隐藏行为，兼顾了美观与实用性。

使用前需注意，该插件主要服务于 Vault 内嵌的 `<audio>` 和 `<video>` 元素，适用于 Markdown 嵌入、Live Preview 及 Canvas 等位置。若你的需求是替换整个播放器界面、添加字幕编辑功能或处理外部流媒体链接，此插件可能无法满足。此外，虽然插件支持移动端，但部分高级交互如“按住倍速”在触摸屏上的体验可能因设备而异，建议先确认是否符合个人操作习惯。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


