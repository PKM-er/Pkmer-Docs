---
uid: 1796981851809010
title: "Obsidian 插件：Expiring Blocks"
tags: ["编辑工具", "效率工具", "界面优化", "obsidian插件"]
description: "可折叠的草稿区，编辑时自动刷新，到期后自动清空。可与 Editor Enhancer 的块拖拽功能配合使用。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Expiring Blocks

> [!Note] 插件名片
> - 插件名称：Expiring Blocks
> - 插件作者：paipa03
> - 插件说明：可折叠的草稿区，编辑时自动刷新，到期后自动清空。可与 Editor Enhancer 的块拖拽功能配合使用。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编辑工具', '效率工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/paipa03/obsidian-expiring-blocks)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?expiring-blocks)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/paipa03/obsidian-expiring-blocks/master/README.md)



## 概述

Expiring Blocks 为笔记提供了自动清理的临时草稿区，解决日常记录中临时信息堆积难清理的痛点。它允许你在笔记中创建带有倒计时徽章的折叠块，用于存放电话号码、链接或灵感碎片。核心机制是“编辑即续期”：只要你在有效期内修改内容，过期时间就会重置；若长期未动，内容会在设定天数后自动清空，仅保留标题框架，实现真正的“即写即忘”。

想象一下，你在每日笔记中记录了一个临时停车位置或一个待验证的链接，但不想手动删除。只需创建一个 Expiring Block，默认 7 天后过期。如果第二天你想起这个信息并补充了细节，倒计时会自动刷新；如果一周后你完全没再碰它，内容会自动消失，笔记保持整洁。这种机制特别适合处理那些“只有一下午有用”的信息，无需你刻意去整理或遗忘。

与普通的待办清单或临时笔记不同，Expiring Blocks 基于纯 Markdown 格式存储，即使禁用插件，内容依然可读且不会丢失，安全性高。它内置了独立的折叠引擎，无需依赖其他插件即可运行，但支持配合 Editor Enhancer 获得类似 Notion 的拖拽体验。此外，过期检查基于笔记内保存的时间戳，确保在多设备同步时，所有平台对“何时过期”的判断保持一致，避免同步冲突。

需要注意的是，过期后的内容是从笔记中彻底删除，而非隐藏，因此重要信息请务必放在块外或定期编辑以续期。插件会在 Obsidian 启动时及运行期间每两小时扫描一次笔记以执行清理，但所有操作均在本地完成，数据不会上传。如果你需要长期归档的临时资料，或者希望过期内容仅隐藏而非删除，此插件可能不适合你。界面支持中英文，默认跟随 Obsidian 语言设置。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


