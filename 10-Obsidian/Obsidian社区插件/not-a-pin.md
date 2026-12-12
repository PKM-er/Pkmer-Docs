---
uid: 1796981870937009
title: "Obsidian 插件：Not a Pin"
tags: ["界面优化", "效率工具", "obsidian插件"]
description: "将固定笔记标签缩小为图标，并保留其图标化图标。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Not a Pin

> [!Note] 插件名片
> - 插件名称：Not a Pin
> - 插件作者：Кирилл Горин
> - 插件说明：将固定笔记标签缩小为图标，并保留其图标化图标。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kirilgorin/not-a-pin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?not-a-pin)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kirilgorin/not-a-pin/master/README.md)



## 概述

Not a Pin 专为解决 Obsidian 中固定标签页占用过多横向空间的问题而设计。它的核心功能是将已固定的笔记标签页收缩为紧凑的图标形式，从而释放侧边栏空间，让界面更加整洁。该插件深度整合了 Iconize 插件，能够直接读取并显示 Iconize 为每篇笔记分配的特定图标，确保固定标签页不仅节省空间，还能通过独特的视觉标识快速区分不同笔记，提升多任务切换时的查找效率。

想象一下，当你同时打开多篇长文进行对比阅读或写作时，传统的固定标签页会挤满顶部栏，导致滚动条频繁出现且难以定位。启用 Not a Pin 后，这些标签页会自动变为小巧的图标，你可以轻松在数十个固定笔记间穿梭。另一个典型场景是当你使用 Iconize 为不同类型的笔记（如会议记录、项目文档）设置了不同颜色或形状的图标时，Not a Pin 能确保这些个性化图标在固定状态下依然清晰可见，避免了因标签页收缩而丢失视觉线索的尴尬。

相比其他仅能缩小标签尺寸的插件，Not a Pin 的最大特色在于其与 Iconize 的深度联动及自动修复机制。它不仅仅是一个静态的样式调整工具，还会持续监控标签页头部变化。如果由于系统更新或插件冲突导致固定标签页的图标被重置为默认样式，Not a Pin 会自动检测并重新应用 Iconize 中保存的原始图标，无需用户手动干预。这种“自愈”能力确保了视觉一致性的长期稳定，减少了维护自定义样式的繁琐工作。

需要注意的是，该插件并非独立运行，它强依赖于 Iconize 插件，且必须开启 Iconize 设置中的“Toggle icon in tabs”选项才能正常显示图标。如果你不使用 Iconize 进行笔记图标管理，或者希望固定标签页保留完整的文字标题而非图标，那么 Not a Pin 并不适合你的需求。此外，虽然插件会自动处理样式，但它不会修改 Iconize 的底层数据，因此不会干扰你原有的图标配置逻辑，但需确保 Obsidian 版本在 1.5 及以上以获得最佳兼容性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


