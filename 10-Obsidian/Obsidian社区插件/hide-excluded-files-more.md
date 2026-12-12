---
uid: 1796981854409000
title: "Obsidian 插件：Hide Excluded Files MORE"
tags: ["效率工具", "界面优化", "文件管理", "obsidian插件"]
description: "在快速切换器和链接建议中隐藏被排除的文件。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Hide Excluded Files MORE

> [!Note] 插件名片
> - 插件名称：Hide Excluded Files MORE
> - 插件作者：RyomaY
> - 插件说明：在快速切换器和链接建议中隐藏被排除的文件。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['效率工具', '界面优化', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ryoma-yama/Hide-Excluded-Files-MORE)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?hide-excluded-files-more)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ryoma-yama/Hide-Excluded-Files-MORE/master/README.md)



## 概述

Hide Excluded Files MORE 旨在解决 Obsidian 核心设置中“排除文件”功能在快速切换器和链接建议中不生效的痛点。它利用 Obsidian 自身的排除文件匹配器，精准地将符合路径模式的文件从这两个特定界面中移除，确保你在通过快捷键切换笔记或输入链接时，不会看到那些已被你主动排除的干扰项，从而提升日常操作效率。

想象一下，你的库中存放着大量临时草稿、系统日志或备份文件，并在核心设置中将其排除。然而，当你按下快速切换器快捷键时，这些文件依然会出现在列表中；或者在正文中输入 `[[` 时，它们也混在候选项里。安装此插件后，这些文件将从上述两个场景中彻底消失，让你能更专注于真正需要引用的活跃笔记，减少视觉噪音和选择困难。

与同类插件相比，该插件的最大特色在于其“最小侵入性”。它严格遵循 Obsidian 原生的排除文件匹配逻辑，包括已配置的路径模式，无需用户重新配置规则。更重要的是，它不修改 Obsidian 的全局元数据索引，因此不会影响搜索、图谱视图、反向链接以及其他依赖索引的插件行为，保证了库的整体一致性。

需要注意的是，由于 Obsidian 未公开过滤快速切换器和链接建议的 API，该插件通过挂钩内部接口实现功能。这意味着如果 Obsidian 更新内部代码，插件可能会暂时失效，需等待作者修复。此外，它仅作用于快速切换器和链接建议，若你希望排除文件在全文搜索或图谱中也不可见，此插件无法满足需求，因为它不改变全局索引。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


