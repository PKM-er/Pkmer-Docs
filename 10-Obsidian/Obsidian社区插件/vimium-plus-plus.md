---
uid: 1796981895149000
title: "Obsidian 插件：Vimium++"
tags: ["效率工具", "快捷键", "界面优化", "obsidian插件"]
description: "像 Vimium 浏览器插件那样，通过提示符点击 UI 元素。还内置了一堆提升体验的小功能。- 该插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vimium++

> [!Note] 插件名片
> - 插件名称：Vimium++
> - 插件作者：potydon
> - 插件说明：像 Vimium 浏览器插件那样，通过提示符点击 UI 元素。还内置了一堆提升体验的小功能。- 该插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['效率工具', '快捷键', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/potydon/obsidian-vimium-plus-plus)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vimium-plus-plus)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/potydon/obsidian-vimium-plus-plus/master/README.md)



## 概述

Vimium++ 为 Obsidian 引入了一套类 Vimium 浏览器的键盘操作层，旨在让用户完全脱离鼠标。插件提供两种核心模式：默认的“阅读模式”下，笔记以阅读视图打开，支持通过 `j`/`k` 滚动、`f` 键显示点击提示来精准定位并激活界面元素；按下 `i` 键可无缝切换至“编辑模式”，此时接管 Obsidian 原生 Vim 键位，按 `Esc` 即可返回阅读模式。这种设计让浏览与编辑之间的切换仅通过单个按键完成，极大提升了纯键盘操作的流畅度。

典型场景包括快速导航与高效编辑。例如，在长文档中，你可以按 `f` 键在屏幕上所有链接、标签页或文件树项上生成字母提示，直接输入对应字母即可点击，无需移动鼠标；在编辑时，若需调整文本结构，可使用 `ys` 系列命令快速为单词或句子添加括号、引号等包裹符号，或利用多光标功能同时修改多处相同内容。此外，Leader 键配合 Which-key 弹窗能直观展示可用快捷键，降低记忆负担。

相比同类插件，Vimium++ 的特色在于其深度集成的 Vim 增强功能与高度可定制性。它不仅复刻了浏览器的 Hint 交互，还扩展了原生 Vim 模式，支持表格单元格内的复杂导航、多光标移动及 Surround 操作。所有按键绑定均支持自定义，既可映射到 Obsidian 命令，也可执行 Shell 命令，并允许通过拖拽调整优先级。Leader 键序列支持分组管理，且能智能识别当前上下文，避免在输入框或特定侧边栏中误触发，提供了比单纯快捷键插件更细腻的控制力。

使用前需注意，该插件会接管部分默认按键行为，若你已使用其他 Leader 键插件或重度依赖鼠标点击，可能需要适应期。它不适合希望保留原生鼠标交互习惯，或对 Vim 键位完全陌生且不愿学习新操作逻辑的用户。此外，自定义 Shell 命令绑定需确保系统环境支持相应终端工具，且部分高级功能如多光标操作需先禁用 Obsidian 自身的冲突快捷键，建议先在测试库中配置以确认兼容性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


