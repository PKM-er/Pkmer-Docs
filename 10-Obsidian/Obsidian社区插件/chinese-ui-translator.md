---
uid: 1796981846877000
title: "Obsidian 插件：Chinese UI Translator"
tags: ["界面优化", "文字处理", "效率工具", "obsidian插件"]
description: "使用离线词典将插件界面和当前主题的样式设置翻译成简体中文，同时保留原始文件和设置值。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Chinese UI Translator

> [!Note] 插件名片
> - 插件名称：Chinese UI Translator
> - 插件作者：Tangerine.Cat
> - 插件说明：使用离线词典将插件界面和当前主题的样式设置翻译成简体中文，同时保留原始文件和设置值。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['界面优化', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tangerine-cat888/chinese-ui-translator)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?chinese-ui-translator)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tangerine-cat888/chinese-ui-translator/master/README.md)



## 概述

Chinese UI Translator 旨在解决 Obsidian 插件界面及当前主题样式设置中的英文标签阅读障碍。它通过离线词典机制，将可识别的英文界面标签和主题样式设置翻译为简体中文。该过程严格保留原始文件、设置值、笔记内容及插件源码，确保在提升可读性的同时不破坏原有数据结构。

典型场景包括汉化常用插件的设置页，以及将自定义主题的样式设置标签转为中文。例如，当你安装了一个功能复杂但界面全英的插件，或启用了带有丰富样式选项的主题时，只需访问对应设置页并执行翻译，即可看到清晰的中文标签。若主题或插件更新，仅针对新增标签进行补充翻译，无需重复处理已有内容。

相比同类工具，该插件支持角色感知词典和受限数字模板，能更精准地处理不同 UI 控件。它具备原子化进度检查点，允许中断后恢复大型翻译任务，并支持通过 DeepSeek、OpenAI 等 AI 服务或 DeepL 进行翻译。特别地，它能独立处理当前主题的 `theme.css` 中的样式设置，且仅上传提取的静态标签，不上传完整源码或笔记内容，兼顾了隐私与灵活性。

使用前需注意，移动端（Android/iPhone）尚未在真机测试，仅验证了桌面模拟环境。动态字符串、原生菜单、图片及部分 iframe 内容可能无法翻译。此外，翻译请求需配置有效的 API 密钥，且取消任务可能无法阻止服务器端计费。如果你需要完全离线且无 API 依赖的翻译，或期望翻译笔记正文内容，此插件并不适合。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


