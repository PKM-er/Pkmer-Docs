---
uid: 1796981896653000
title: "Obsidian 插件：Yazi FM"
tags: ["文件管理", "快捷键", "第三方工具集成", "效率工具", "obsidian插件"]
description: "在你的仓库里用 Yazi：默认按键和行为跟 Yazi 完全一样，还支持你自己的 keymap.toml 和 yazi.toml。啥都不用重新学。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Yazi FM

> [!Note] 插件名片
> - 插件名称：Yazi FM
> - 插件作者：zulerne
> - 插件说明：在你的仓库里用 Yazi：默认按键和行为跟 Yazi 完全一样，还支持你自己的 keymap.toml 和 yazi.toml。啥都不用重新学。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '快捷键', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zulerne/obsidian-yazi)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?yazi-fm)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zulerne/obsidian-yazi/master/README.md)



## 概述

Yazi FM 将终端文件管理器 Yazi 的完整体验引入 Obsidian，核心在于复用你已有的 Yazi 配置。它直接读取你本地的 `keymap.toml` 和 `yazi.toml`，这意味着你在终端中习惯的按键组合、排序规则以及插件行为，在笔记库中完全一致。你无需重新记忆一套新的快捷键，原本熟悉的 `j`/`k` 移动、`l` 进入目录等操作在此处原样生效，实现了零学习成本的无缝迁移。

典型场景如快速整理大量笔记：你可以像操作终端文件一样，用 `Space` 多选文件，`y` 复制、`x` 剪切，然后粘贴到目标文件夹。另一个例子是深度搜索，通过 `search --via=fd` 或 `rg` 递归查找文件名或内容，无需安装外部工具。若你常使用 `smart-enter` 或 `jump-to-char` 等 Yazi 插件，它们在 Obsidian 中也有内置对应功能，操作逻辑保持不变，极大提升了文件管理的效率。

相比其他文件浏览插件，Yazi FM 的最大特色是“配置同源”。它不发明新键位，而是严格遵循 Yazi 的键位优先级逻辑（`prepend`、`keymap`、`append`）。此外，它支持非拉丁语系键盘布局，能自动识别物理位置或输入字符，避免按键冲突。文件操作深度集成 Obsidian，重命名和移动会自动更新内部链接，删除遵循 Obsidian 的回收站设置，确保了笔记库的完整性。

使用前需注意，该插件仅支持桌面端。它不支持 Yazi 的部分高级功能，如多标签页（`tab_create`）、硬链接、批量重命名及任务管理器，这些功能在设置页会被标记为不可用。如果你不习惯 Vim 风格操作，或依赖 Yazi 的标签页管理功能，此插件可能不适合你。建议先熟悉 Yazi 基础操作，再启用此插件，以免因键位冲突造成困惑。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


