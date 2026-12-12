---
uid: 1796981865936000
title: "Obsidian 插件：Memos Bridge"
tags: ["第三方工具集成", "文件管理", "效率工具", "obsidian插件"]
description: "将自托管的 Memos（支持最新的 /api/memos 和旧版 /api/v1）同步到 Obsidian，支持附件自动下载，且更新笔记时不会破坏原有内容。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Memos Bridge

> [!Note] 插件名片
> - 插件名称：Memos Bridge
> - 插件作者：will ray
> - 插件说明：将自托管的 Memos（支持最新的 /api/memos 和旧版 /api/v1）同步到 Obsidian，支持附件自动下载，且更新笔记时不会破坏原有内容。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/santimental0617-cyber/obsidian-memos-bridge)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?memos-bridge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/santimental0617-cyber/obsidian-memos-bridge/master/README.md)



## 概述

Memos Bridge 专为自托管 Memos 用户设计，核心功能是将 Memos 笔记同步至 Obsidian。它完美适配已移除旧版接口的最新 Memos 版本，解决了旧同步插件因接口变更导致的报错问题，同时向下兼容旧版接口，确保不同版本的 Memos 用户都能顺畅使用。

典型场景如：你日常在 Memos 记录灵感，希望这些内容自动出现在 Obsidian 的每日笔记中；或者你在 Memos 中上传了截图和文件，希望它们自动下载并嵌入到 Obsidian 笔记里，无需手动复制粘贴。插件支持配置公网与内网双地址，当主服务器不可达时自动切换至本地地址，适合网络环境多变的用户。

相比同类插件，其最大特色是“无损局部增量更新”。通过特定标记精准更新同步区块，绝不覆盖你在同一篇笔记中手写的批注、总结或额外内容，保护了你的个人创作。此外，它支持附件自动下载并转为 Obsidian 双链格式，设置面板内置原生文件夹模糊搜索，配置路径更直观准确。

使用前需注意，该插件仅支持自托管的 Memos 实例，不适用于 Memos 官方云服务。若你不需要将 Memos 内容同步到 Obsidian，或主要依赖其他笔记工具，则无需安装。插件未通过 Obsidian 官方人工审核，请自行评估风险。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


