---
uid: 1796981892811000
title: "Obsidian 插件：Vault Content Sync"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "将本地笔记与 WebDAV 文件夹进行对比，在不改动文件的情况下检查内容冲突。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Content Sync

> [!Note] 插件名片
> - 插件名称：Vault Content Sync
> - 插件作者：LLLLAAAA
> - 插件说明：将本地笔记与 WebDAV 文件夹进行对比，在不改动文件的情况下检查内容冲突。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/llllaaaa2333/vault-content-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-content-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/llllaaaa2333/vault-content-sync/master/README.md)



## 概述

Vault Content Sync 专为解决 Obsidian 笔记与 WebDAV 云端存储之间的内容同步难题而设计。它通过对比本地笔记与远程文件夹的内容，帮助用户在修改前直观地检查冲突，而非盲目覆盖。核心功能包括精确识别笔记、YAML 元数据及附件的差异，并在存在共同版本时，提供保守的行级三方合并策略，确保数据一致性。

典型使用场景包括多设备协作或定期备份。例如，当你在笔记本上编辑了某篇笔记，而云端已有另一版本时，插件会清晰展示两处修改；若修改位于不同段落，它会自动合并；若发生重叠冲突，则暂停并等待你手动选择保留哪一侧，或手动编辑最终结果，避免数据丢失。

相比常见的自动同步工具，该插件更强调“先检查后提交”的安全机制。它严格保留原始换行符、BOM 标记及本地 `updated` 字段，防止格式意外变更。此外，它具备中断恢复能力，能在网络波动或操作中断后保留原始版本并重新校验前置条件，确保写入安全。对于无法确定共同基线的不同内容，它不会强行自动合并，而是交由用户判断。

使用前请注意，该插件仅支持 Obsidian 桌面版（1.14.4 及以上），不支持移动端。它依赖 Node.js 文件系统 API，拥有较高的系统权限，但仅操作当前 Vault 并自动排除 `.obsidian` 等配置目录。若你的 WebDAV 服务器不支持强 ETag 或条件请求，同步功能将受限。此外，它不支持目录重命名识别及字符级合并，不适合需要全自动、无干预同步或移动端同步的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


