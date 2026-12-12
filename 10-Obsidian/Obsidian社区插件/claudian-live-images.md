---
uid: 1796981847057000
title: "Obsidian 插件：Claudian Live Images"
tags: ["obsidian插件"]
description: "在 Claudian 的实时回复中加载嵌入的仓库图片，以便后台对话能够完成渲染。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Claudian Live Images

> [!Note] 插件名片
> - 插件名称：Claudian Live Images
> - 插件作者：reddington
> - 插件说明：在 Claudian 的实时回复中加载嵌入的仓库图片，以便后台对话能够完成渲染。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['obsidian插件']
> - 项目地址：[点我访问](https://github.com/hassiumred/claudian-live-images)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?claudian-live-images)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hassiumred/claudian-live-images/master/README.md)



## 概述

Claudian Live Images 是一款专为 Obsidian 桌面端设计的配套插件，旨在解决 Claudian 插件在后台对话中因加载嵌入图片而导致的状态指示延迟问题。当 Claudian 的实时回复包含使用 Obsidian 语法 `![[image.png]]` 引用的本地图片时，该插件会将这些图片的加载策略从“懒加载”改为“立即加载”。这一机制确保了即使对话标签页处于后台隐藏状态，Claudian 也能迅速完成渲染，从而准确更新“已完成”或“未读”的状态标记，避免用户因状态滞后而误判对话进度。

假设你正在使用 Claudian 进行长文本生成，其中穿插了多张笔记中的截图或图表。在旧版行为下，如果该对话不在当前活动标签页，图片加载会阻塞状态更新，导致你切回该标签时看到的状态可能不准确。启用本插件后，无论对话是否在后台，图片都会即时加载并触发状态更新。另一个场景是当你快速切换多个包含图片的 AI 对话时，插件能确保每个后台对话的状态指示灯都能及时变绿或显示未读标记，提升多任务处理时的视觉反馈效率。

与同类仅优化显示效果的插件不同，Claudian Live Images 专注于解决特定的状态同步逻辑。它仅针对 Claudian 的“实时回复”中的图片进行加载策略调整，而不会影响你手动输入的消息或重新打开的历史聊天记录中的图片加载行为。此外，该插件不修改 Claudian 的核心文件、你的笔记内容或保存的聊天记录，也不发起任何网络请求或收集遥测数据，保持了极高的安全性和非侵入性，仅作为 Claudian 的一个轻量级补丁存在。

需要注意的是，本插件仅适用于 Obsidian 桌面版，且必须预先安装并启用 Claudian 插件才能发挥作用，它本身不提供模型配置或安装 Claudian 的功能。由于该插件依赖于 Claudian 的内部实时消息标记机制，如果未来 Claudian 官方版本修复了此图片加载延迟问题，本插件将不再必要。此外，该插件仅在特定版本的 Obsidian 和 Claudian 组合下经过验证，其他版本或平台可能存在未预见的兼容性问题，建议在升级前留意插件的适用性说明。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


