---
uid: 1796981879473000
title: "Obsidian 插件：Proton-SDK-Sync"
tags: ["文件管理", "第三方工具集成", "安全与隐私", "备份与恢复", "obsidian插件"]
description: "你的仓库和 Proton Drive 之间支持端到端加密的双向同步，具备三方冲突检测功能，并专为 Linux 服务器提供了无头守护进程。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Proton-SDK-Sync

> [!Note] 插件名片
> - 插件名称：Proton-SDK-Sync
> - 插件作者：ondreu
> - 插件说明：你的仓库和 Proton Drive 之间支持端到端加密的双向同步，具备三方冲突检测功能，并专为 Linux 服务器提供了无头守护进程。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '安全与隐私', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ondreu/proton-sdk-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?proton-sdk-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ondreu/proton-sdk-sync/master/README.md)



## 概述

Proton-SDK-Sync 实现了 Obsidian 库与 Proton Drive 之间的端到端加密双向同步。它基于 Proton 官方 SDK，在本地完成加密，确保笔记、附件及 `.obsidian` 配置在传输过程中始终处于加密状态。核心功能包括全库同步、重命名保留版本历史，以及独特的三方冲突检测机制，能够准确识别离线期间的编辑差异，避免误覆盖。

典型场景适用于多设备协作与隐私敏感用户。例如，你在笔记本上修改笔记，手机端离线期间也编辑了同一篇文档，恢复同步后插件会识别出这是真正的双重编辑，并让你选择保留本地、云端或两者并存，而非简单覆盖。另一个场景是日常笔记的双端创建，若开启合并选项，当两端创建同名笔记且内容呈前缀关系时，系统会自动保留较长版本，无需手动处理冲突。

相比同类插件，其特色在于重命名操作被视为移动而非删除新建，从而完整保留云端版本历史；同时提供“防大规模删除”保护，当检测到本地文件大量消失（如 SD 卡未挂载）时，会暂停同步并询问，防止误删云端数据。此外，它支持生成 Proton 公共链接分享文件，并允许通过 glob 模式排除特定路径或限制大文件同步。

使用前需注意，该插件会写入并可能删除库内文件，且未经过外部安全审计，务必保留独立备份。它不适合需要实时毫秒级同步的场景，因为首次同步大型库耗时较长且需保持 Obsidian 开启。若你依赖 Obsidian Sync 的特定功能或不需要 Proton Drive 服务，此插件并非必要选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


