---
uid: 1796981845623002
title: "Obsidian 插件：Better Line Breaks"
tags: ["编辑工具", "文字处理", "效率工具", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Better Line Breaks

> [!Note] 插件名片
> - 插件名称：Better Line Breaks
> - 插件作者：qianhanglv
> - 插件说明：
> - 插件分类：['编辑工具', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/qianhanglv/obsidian-better-line-breaks)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?typora-flow)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/qianhanglv/obsidian-better-line-breaks/master/README.md)



## 概述

Better Line Breaks 旨在解决从 Typora 迁移至 Obsidian 后常见的换行体验割裂问题。它重新定义了回车键的行为：按下 Enter 始终插入两个换行符以形成标准段落，Shift+Enter 则插入单个换行符作为段内软换行。此外，它优化了段首退格逻辑，使光标能干净地回退至上一段末尾，并在粘贴纯文本时自动将硬换行整理为清晰的段落结构，同时保留 Markdown 语法不被误改。

想象你在撰写长文时，需要频繁调整段落间距或合并短行。以前你可能需要手动删除多余的空行或反复按退格键，现在只需在段首按一次 Backspace，插件会根据前置换行符数量智能移除，确保光标始终落在正常文本行上。另一个场景是复制网页或文档中的纯文本，直接粘贴后，原本因排版产生的单换行会被自动识别并转换为独立的段落，无需手动清理格式。

相比原生行为，该插件的核心特色在于对“软换行”和“段间距”的视觉优化。它将空行渲染为较短的段落间隙，而非全高空白，使文档更紧凑。同时，它具备输入法安全机制，在中文、日文或韩文输入法组词期间，Enter 键保持默认选择候选词的功能，不会触发段落换行，这对中文用户至关重要。列表、代码块和数学公式等复杂结构则完全保留 Obsidian 原生行为，避免干扰。

使用前请务必在 Obsidian 设置中关闭“严格换行”（Strict line breaks），否则 Shift+Enter 产生的软换行会被渲染为空格，导致段落合并。该插件目前仅支持桌面端，且不会处理已包含空行的粘贴文本，视其为有意结构。如果你主要使用移动端，或依赖 Obsidian 原生换行逻辑进行特定排版，此插件可能不适用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


