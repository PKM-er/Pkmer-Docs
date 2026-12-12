---
uid: 1796981851498002
title: "Obsidian 插件：Emphasis Style"
tags: ["快捷键", "编辑工具", "文字处理", "obsidian插件"]
description: "自定义加粗和斜体快捷键，插入你偏好的标记，比如 _斜体_ 和 **加粗**。切换关闭时，会自动移除对应类型的标记。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Emphasis Style

> [!Note] 插件名片
> - 插件名称：Emphasis Style
> - 插件作者：prometheus-maker
> - 插件说明：自定义加粗和斜体快捷键，插入你偏好的标记，比如 _斜体_ 和 **加粗**。切换关闭时，会自动移除对应类型的标记。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['快捷键', '编辑工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/prometheus-maker/emphasis-style)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?emphasis-style)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/prometheus-maker/emphasis-style/master/README.md)



## 概述

Emphasis Style 旨在解决 Obsidian 默认快捷键强制使用星号标记斜体和加粗的问题，允许用户自定义插入的标记符号。核心功能是将 Ctrl/Cmd+I 和 Ctrl/Cmd+B 的行为与个人偏好对齐，例如将斜体改为下划线 `_italic_`，加粗改为双下划线 `__bold__`。插件保留了原有的按键习惯和操作逻辑，仅改变生成的文本标记，确保笔记格式符合个人审美或团队规范。

典型场景包括撰写技术文档或学术笔记时，习惯使用下划线表示强调而非星号。例如，当光标位于单词中间按下快捷键，插件会直接包裹下划线标记；若笔记中已存在星号标记的斜体，再次按下快捷键也能正确移除。此外，它支持多光标编辑和跨行选择，无论是处理单个单词还是整段文字，都能无缝适配，无需手动调整格式。

相比同类插件，Emphasis Style 的最大特色在于其“无感”集成。它接管了 Obsidian 所有触发粗斜体的入口，包括快捷键、命令面板、右键菜单以及移动端工具栏，无需额外绑定按键。它具备智能识别能力，能同时识别星号和下划线标记，混合风格的笔记也能正常切换。此外，它对嵌套格式处理细致，如加粗内的斜体可逐层切换，且每次操作仅产生一步撤销记录，光标位置保持稳定。

使用前需注意，该插件主要服务于标记符号的偏好定制，若你需要复杂的排版样式或自动格式化，它可能不够用。它不会改变 Obsidian 对单词内部下划线的处理逻辑，例如 `snake_case` 中的下划线不会被误判。关闭插件后，Obsidian 会立即恢复默认的星号行为。如果你依赖特定的自动化脚本或希望保持笔记库内标记符号绝对统一（例如严禁出现星号），请确保团队或个人规范与插件默认设置一致，以避免格式冲突。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


