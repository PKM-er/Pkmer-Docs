---
uid: 1796981843421000
title: "Obsidian 插件：Access Keys"
tags: ["快捷键", "界面优化", "效率工具", "obsidian插件"]
description: "在弹窗、菜单和工作区中，通过 Alt+字母访问键激活按钮、开关、下拉菜单和输入框。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Access Keys

> [!Note] 插件名片
> - 插件名称：Access Keys
> - 插件作者：Michael Naumov
> - 插件说明：在弹窗、菜单和工作区中，通过 Alt+字母访问键激活按钮、开关、下拉菜单和输入框。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['快捷键', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mnaoumov/obsidian-access-keys)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?access-keys)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mnaoumov/obsidian-access-keys/master/README.md)



## 概述

Access Keys 为 Obsidian 引入了类似桌面应用的标准键盘访问键机制，允许用户通过按住 Alt 键（macOS 为 Ctrl+Option）并配合字母键，直接激活界面中的按钮、开关、下拉菜单及输入框。该功能覆盖了弹窗、右键菜单以及当前聚焦的工作区面板，让原本需要鼠标点击或连续按 Tab 键才能定位的操作，简化为一次性的快捷键组合，显著提升了纯键盘操作的效率。

在典型的使用场景中，当你打开设置界面调整插件选项时，按住 Alt 键即可看到每个配置项旁浮现对应的字母提示，直接按下该字母即可切换开关或聚焦输入框，无需寻找鼠标位置。同样，在处理文件右键菜单时，按住 Alt 键后按对应字母即可快速选择“重命名”或“删除”等操作，避免了在长列表中反复使用方向键上下移动的繁琐过程。

相比 Vimium 等依赖触发键显示随机提示字符的插件，Access Keys 采用基于控件标签的稳定助记字母，确保同一对话框每次打开时按键提示保持一致，且无需额外的触发步骤。它还能智能识别已绑定的全局快捷键，确保自定义热键始终优先执行，不会与系统或插件的现有快捷键产生冲突，实现了更无缝的键盘交互体验。

需要注意的是，该插件主要服务于桌面端用户，旨在优化复杂对话框和菜单的导航体验，而非替代 Vim 模式下的全局编辑操作。如果你主要依赖鼠标操作，或者对键盘快捷键的记忆负担敏感，可能无法从中获得显著收益。此外，由于它依赖于控件标签生成字母，极少数无明确标签的自定义控件可能无法生成有效的访问键，建议先通过演示库体验以确认其是否符合你的工作流。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


