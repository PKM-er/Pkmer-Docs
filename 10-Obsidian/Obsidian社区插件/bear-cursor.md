---
uid: 1796981845517002
title: "Obsidian 插件：Bear Cursor"
tags: ["样式与美化", "界面优化", "编辑工具", "obsidian插件"]
description: "添加一个受 Bear 启发的红色、轻柔闪烁的 2px 光标，支持行高匹配和减少动态效果。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bear Cursor

> [!Note] 插件名片
> - 插件名称：Bear Cursor
> - 插件作者：tuatara
> - 插件说明：添加一个受 Bear 启发的红色、轻柔闪烁的 2px 光标，支持行高匹配和减少动态效果。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['样式与美化', '界面优化', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/cherishh/obsidian-bear-cursor)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bear-cursor)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/cherishh/obsidian-bear-cursor/master/README.md)



## 概述

Bear Cursor 旨在为 Obsidian 用户提供一个视觉上更舒适的红色插入光标，其宽度固定为 2 像素，并带有柔和的闪烁效果。这一设计灵感源自知名笔记应用 Bear，核心功能在于替换原生光标，使其在编辑时更具辨识度且视觉干扰更小。插件会自动匹配当前行的行高，确保光标在不同字体大小和行距设置下都能保持对齐，无需用户手动调整任何参数或依赖特定的主题样式。

在日常写作中，当你长时间盯着屏幕阅读或输入长段落时，细长的红色光标比默认光标更易于追踪，有助于减少视觉疲劳。例如，在撰写长篇文档或进行密集的代码/文本编辑时，这种高对比度的光标能帮助你更准确地定位输入点。此外，如果你偏好 Bear 的极简美学风格，即使不安装完整的 Bear Style 主题，仅使用此插件也能快速获得类似的光标体验，提升整体编辑界面的协调感。

与同类光标美化插件相比，Bear Cursor 的最大特色在于其极低的资源占用和零配置特性。它不依赖任何外部 CSS 片段、主题或账户登录，完全独立运行。特别值得注意的是，插件深度集成了系统的“减少动态效果”偏好：当操作系统开启该选项时，光标将保持常亮而不闪烁，这对对闪烁敏感的用户非常友好。同时，它采用 CodeMirror 层 API 实现，确保了在 Live Preview 和 Source 模式下的稳定表现，且不会干扰文本选择或撤销历史。

需要注意的是，该插件目前仅支持桌面端，且对 Obsidian 版本有最低要求。如果你正在使用 Vim 模式或依赖输入法（IME）进行复杂组合输入，虽然插件设计为让位给这些功能，但相关交互尚未经过全面测试，可能存在兼容性风险。此外，如果你已经安装了其他替换光标的插件或通过 CSS 隐藏了原生光标，可能会产生冲突。对于追求原生光标行为、或者主要在移动端使用 Obsidian 的用户，此插件并非必要选项。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


