---
uid: 1796981852728000
title: "Obsidian 插件：Folder Readme Tooltip"
tags: ["文件管理", "界面优化", "导航与状态栏", "obsidian插件"]
description: "在文件浏览器中悬停文件夹时，显示该文件夹的 README 描述。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Folder Readme Tooltip

> [!Note] 插件名片
> - 插件名称：Folder Readme Tooltip
> - 插件作者：unagitechlab
> - 插件说明：在文件浏览器中悬停文件夹时，显示该文件夹的 README 描述。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '界面优化', '导航与状态栏', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/unagitechlab/folder-readme-tooltip)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?folder-readme-tooltip)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/unagitechlab/folder-readme-tooltip/master/README.md)



## 概述

Folder Readme Tooltip 旨在解决 Obsidian 文件侧边栏中文件夹缺乏直观说明的问题。它的核心功能是在你鼠标悬停在文件夹上时，自动显示该文件夹的简短描述。这些描述通常提取自文件夹内的 README或索引笔记，如果笔记中包含 `description` 属性，则优先使用该属性；否则，系统会自动抓取标题下方的第一段文字作为展示内容，帮助用户快速了解每个目录的用途。

典型使用场景包括管理大型知识库或项目库。例如，在一个包含“研究”、“报告”和“归档”等多个子文件夹的根目录下，你可以为每个子文件夹创建对应的 README 笔记，并在其中用一两句话概括其内容。当你在侧边栏浏览时，只需将鼠标移入“研究”文件夹，即可立即看到其描述，无需点击进入查看，从而大幅减少在深层目录中迷失或重复打开笔记的次数。

相比其他仅支持固定文件名的插件，Folder Readme Tooltip 提供了更灵活的来源配置。你可以指定读取 `README.md`、`index.md` 或与文件夹同名的笔记。其独特之处在于支持“父级表格”功能：如果子文件夹没有独立的说明笔记，插件会自动从父文件夹的 README 中查找对应的表格行来获取描述。此外，它还支持在文件夹名称旁以浅色文字直接显示描述，并完美适配 Obsidian 的英文和日文界面。

需要注意的是，该插件仅支持桌面端，因为移动端没有鼠标悬停交互，因此无法触发显示效果。它不适合那些希望在不移动鼠标、仅通过视觉扫描侧边栏就能获取所有文件夹信息的用户，除非你手动开启“在名称旁显示”选项，但这可能会因侧边栏宽度限制而影响阅读体验。另外，描述内容最长显示 280 个字符，且插件完全本地运行，不收集任何数据，适合注重隐私且主要使用电脑端 Obsidian 的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


