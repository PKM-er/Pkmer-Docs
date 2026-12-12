---
uid: 1796981846892003
title: "Obsidian 插件：Chrome Notepad Sync"
tags: ["第三方工具集成", "备份与恢复", "效率工具", "obsidian插件"]
description: "将你的仓库以 Markdown 格式发送到你的个人 Chrome Notepad 账户。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Chrome Notepad Sync

> [!Note] 插件名片
> - 插件名称：Chrome Notepad Sync
> - 插件作者：Rajdeep
> - 插件说明：将你的仓库以 Markdown 格式发送到你的个人 Chrome Notepad 账户。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '备份与恢复', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/barmanrajdeep/chrome-notepad-obsidian-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?chrome-notepad-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/barmanrajdeep/chrome-notepad-obsidian-sync/master/README.md)



## 概述

Chrome Notepad Sync 将你的 Obsidian 笔记库单向同步至个人 Chrome Notepad 账户，实现本地 Markdown 文件与云端文件夹的一一对应。它并非双向同步工具，而是作为备份或只读副本存在：Obsidian 中的更新会覆盖云端对应文件，但云端的手动编辑在源文件未变时会被保留；若在 Obsidian 中删除文件，云端副本依然完整保留，不会随之消失。

典型场景包括为重要笔记建立云端只读备份，或在不方便打开 Obsidian 时通过浏览器快速查阅。例如，你可以将工作笔记库同步至 Chrome Notepad，在出差途中用手机浏览器查看最新内容；或者在更换电脑前，利用此插件将旧库内容完整迁移至云端，确保数据不丢失且格式可读。

相比其他同步插件，其核心特色在于“单向只读”与“编辑保留”机制。它允许你在云端对笔记进行轻微修改（如添加批注），只要 Obsidian 源文件未变动，这些云端修改就不会被覆盖。此外，插件具备加密元数据备份功能，若本地插件数据丢失，可通过服务器备份恢复文件映射关系，且同步令牌无法读取笔记正文，增强了安全性。

使用前需确保 Chrome Notepad 账户已启用可恢复加密，且同步令牌有效期为 90 天，过期后需重新生成。该插件仅支持 512 KiB 以下的 Markdown 文件，附件不会同步，Obsidian 特有的嵌入和前置元数据仅作为纯文本保存。它不适合需要双向实时同步、依赖附件云端访问或要求笔记内容绝对私密（因令牌权限涉及元数据读取）的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


