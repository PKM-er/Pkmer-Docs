---
uid: 1796981852617000
title: "Obsidian 插件：Fold memory"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "在仓库中保留 Fold 记忆空间笔记的只读副本。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Fold memory

> [!Note] 插件名片
> - 插件名称：Fold memory
> - 插件作者：Player One AI
> - 插件说明：在仓库中保留 Fold 记忆空间笔记的只读副本。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/1p-dev/fold-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?fold-memory)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/1p-dev/fold-obsidian/master/README.md)



## 概述

Fold memory 插件旨在解决 Obsidian 与 Fold 记忆空间之间的数据隔离问题，核心功能是将 Fold 空间内的笔记以只读副本形式同步至本地库。它仅同步 `inbox/` 和 `managed/` 文件夹中的笔记，明确排除参考文档和指导文件，确保你无需离开 Obsidian 即可通过图谱、反向链接和搜索功能，直观地浏览智能体所学习的内容。

典型场景包括查阅智能体的学习轨迹或补充上下文。例如，你可以直接在 Obsidian 中搜索某段智能体生成的笔记，利用反向链接发现其与其他知识的关联；或者在 `inbox/` 文件夹中新建笔记，将其作为待整理内容提交给 Fold，由智能体后续自动归档到正确位置。

相比普通同步插件，Fold memory 具备双向同步与冲突保护机制。开启发送功能后，你的编辑会在停止输入一分钟或手动同步时回传至 Fold。若检测到版本冲突，插件不会覆盖你的修改，而是将本地编辑保存为独立的 `local edit` 文件供你手动合并。此外，它具备严格的安全边界，绝不覆盖本地已有文件，也不会在本地删除或重命名笔记时影响远程数据。

使用前需注意，该插件目前仅经过桌面端测试，移动端兼容性未经验证。它不适合需要完全离线或高度敏感数据的场景，因为开启发送功能意味着你的编辑将暴露给共享空间的成员及智能体。若你信任度较低，建议关闭发送功能仅做只读查看，并禁用 Dataview 等可能执行笔记内脚本的插件，以防止潜在的安全风险。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


