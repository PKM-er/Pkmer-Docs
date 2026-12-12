---
uid: 1796981849952001
title: "Obsidian 插件：Default Fold Properties"
tags: ["界面优化", "效率工具", "obsidian插件"]
description: "打开笔记时默认折叠 frontmatter 属性。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Default Fold Properties

> [!Note] 插件名片
> - 插件名称：Default Fold Properties
> - 插件作者：shallow
> - 插件说明：打开笔记时默认折叠 frontmatter 属性。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/shallow-products/obsidian-default-fold-properties)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?default-fold-properties)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/shallow-products/obsidian-default-fold-properties/master/README.md)



## 概述

Default Fold Properties 旨在解决 Obsidian 中打开笔记时属性区（Frontmatter）默认展开导致的视觉干扰问题。该插件的核心功能是让笔记在打开时自动折叠属性区域，保持正文视图的整洁与专注。它通过拦截 Obsidian 的预渲染折叠管理器，确保笔记在首帧加载时即为折叠状态，从而彻底消除因属性展开或动画延迟引起的布局偏移，实现零视觉抖动（CLS = 0）的平滑体验。

典型使用场景包括日常快速浏览大量笔记时，避免属性区占据过多屏幕空间，让正文内容第一时间呈现。例如，当你从搜索列表快速切换查看多篇笔记时，无需手动反复折叠属性区，即可直接阅读正文；或者在移动端小屏幕上，折叠后的属性区能节省宝贵的垂直空间，提升阅读舒适度。

相比同类插件，其特色在于提供了两种可定制的折叠模式：一种是“记住状态（默认折叠）”，即笔记初始折叠，但如果你手动展开过，下次打开时会保持展开状态；另一种是“始终折叠”，无论之前操作如何，每次打开都强制折叠。此外，插件内置了“重置所有折叠状态”功能，能安全清除存储中的属性折叠标记而不影响标题或列表的折叠，且全程离线运行，无外部依赖或数据收集。

使用前需注意，该插件仅针对 YAML属性区的折叠行为，不影响笔记中其他元素（如标题、列表）的折叠状态。如果你希望属性区始终展开以便快速编辑元数据，或者依赖属性区作为主要导航界面，则不适合使用此插件。建议根据个人的笔记阅读习惯选择“记住状态”或“始终折叠”模式，以平衡便捷性与一致性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


