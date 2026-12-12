---
uid: 1796981860358000
title: "Obsidian 插件：Langdock Sync"
tags: ["第三方工具集成", "文件管理", "效率工具", "obsidian插件"]
description: "用 Langdock 同步 Obsidian 笔记。- 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Langdock Sync

> [!Note] 插件名片
> - 插件名称：Langdock Sync
> - 插件作者：Nico Blum
> - 插件说明：用 Langdock 同步 Obsidian 笔记。- 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nblum/obsidian-langdock-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?langdock-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nblum/obsidian-langdock-sync/master/README.md)



## 概述

Langdock Sync 将 Obsidian 中的 Markdown 笔记及附件同步至 Langdock 知识库。它允许为 Vault 内的不同文件夹指定对应的知识库，并依据 YAML 属性筛选需要同步的内容。插件支持手动触发或自动定期同步，并在同步前提供预览功能，清晰展示即将上传、更新或删除的文件，确保数据流转可控。

假设你维护着产品文档库，可将“发布说明”文件夹映射到 Langdock 的“产品手册”知识库，将“客户支持”文件夹映射到“支持档案”。当你在 Obsidian 中修改某篇支持指南时，插件会自动检测变更，并在下次同步时将其更新到对应的支持档案中，无需手动复制粘贴或重新上传。

与仅支持单向备份的工具不同，该插件具备双向状态感知能力。文件头部会显示同步状态徽章，紫色代表未同步，黄色代表本地有更新，蓝色代表已同步。此外，它支持通过 YAML 属性（如 `classification: public`）精细控制哪些笔记进入知识库，并允许为附件单独配置分类，实现了比简单文件夹映射更细粒度的权限与内容管理。

使用前需确保拥有 Langdock 工作区的 API 密钥，且笔记必须包含有效的 `classification` 属性（public 或 internal），否则无法同步。该插件不支持通过 API 上传图片文件（如 JPG、PNG），若需同步图片，必须手动上传至 Langdock 库。此外，自动同步功能默认关闭，需手动开启；若 Vault 结构复杂或依赖图片自动同步，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


