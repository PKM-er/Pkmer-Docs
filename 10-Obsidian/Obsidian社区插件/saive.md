---
uid: 1796981882473000
title: "Obsidian 插件：Saive Sync"
tags: ["第三方工具集成", "文件管理", "效率工具", "obsidian插件"]
description: "将你的 Saive.my 库同步到仓库中，以 Markdown 文件的形式保存。需要拥有 Saive.my 账户。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Saive Sync

> [!Note] 插件名片
> - 插件名称：Saive Sync
> - 插件作者：Dan Seaman
> - 插件说明：将你的 Saive.my 库同步到仓库中，以 Markdown 文件的形式保存。需要拥有 Saive.my 账户。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/dseaman/saive-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?saive)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/dseaman/saive-obsidian/master/README.md)



## 概述

Saive Sync 将你在 Saive.my 上保存的网络文章、视频、食谱和论文同步为 Obsidian 库中的 Markdown 文件。它自动拉取带有摘要、标签和高亮的内容，使其直接融入你的笔记系统，从而在搜索、反向链接和关系图谱中与个人笔记并列显示，无需手动复制粘贴。

典型场景如：你在浏览网页时通过 Saive 收藏了一篇技术博客，插件会将其转化为本地笔记，你可以立即在 Obsidian 中通过双向链接引用它，或在图谱中查看它与现有知识体系的关联。另一个例子是保存多篇论文后，插件会持续更新这些文件，确保你看到的始终是最新版本，同时保留你本地添加的批注。

相比其他同步工具，该插件采用单向只读同步，绝不向 Saive 发送任何本地数据，保障隐私安全。它具备冲突保护机制，若你修改了同步笔记而源文件更新，插件会备份你的版本至特定文件夹而非直接覆盖。此外，删除操作也经过安全处理，Saive 端的删除会移至 Obsidian 回收站，避免误删重要内容。

使用前需注册免费的 Saive.my 账号，且同步仅限桌面和移动端自动执行，不支持实时双向编辑。如果你需要频繁在 Saive 和 Obsidian 之间双向修改同一段文字，或依赖非 Markdown 格式的富媒体交互，此插件可能不适合。它主要服务于“收集-整理”工作流，而非实时协作编辑场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


