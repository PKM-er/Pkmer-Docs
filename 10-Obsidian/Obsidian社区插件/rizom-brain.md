---
uid: 1796981882161002
title: "Obsidian 插件：Rizom Brain"
tags: ["第三方工具集成", "文件管理", "图片与PDF", "备份与恢复", "obsidian插件"]
description: "让你的仓库和 Rizom 大脑保持同步：笔记和图片双向互通，重命名就是重命名，两边做的修改都不会丢。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Rizom Brain

> [!Note] 插件名片
> - 插件名称：Rizom Brain
> - 插件作者：Rizom
> - 插件说明：让你的仓库和 Rizom 大脑保持同步：笔记和图片双向互通，重命名就是重命名，两边做的修改都不会丢。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '图片与PDF', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rizom-ai/obsidian-rizom-brain)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?rizom-brain)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rizom-ai/obsidian-rizom-brain/master/README.md)



## 概述

Rizom Brain 将本地 Obsidian 仓库与你的 Rizom 大脑实时同步，确保笔记和图片在两端双向流动。它让 Obsidian 保持本地离线的高速体验，同时在后台自动处理数据更新。无论是你在本地编辑还是在大脑端修改，变更都会在约一秒内同步到另一端，且重命名操作也会同步执行，确保两边文件状态始终一致。

典型场景包括：你在通勤路上用手机端 Rizom 大脑记录灵感，回到电脑前打开 Obsidian，笔记已自动出现在仓库中；或者你在本地整理文档时，修改会即时上传，无需手动保存或导出。若某篇笔记在两端同时被修改，插件会将大脑端的版本同步到本地，并将你的本地版本备份至 `Conflicts/` 文件夹，通过“比较并解决冲突”命令可并排查看两者，选择保留哪一版即可，确保没有任何内容丢失。

相比其他同步插件，Rizom Brain 的特色在于深度集成语义功能。它不仅同步文件，还能调用大脑的索引能力，通过“显示相关条目”面板列出与当前笔记语义最近的条目，或通过“询问大脑”面板直接向大脑提问，获取基于其持有内容的回答及来源。此外，它支持将选中文本直接作为新笔记发送到大脑，并允许管理员一键发布条目，这些功能需要较新版本的 Rizom 大脑支持。

使用前需注意，该插件要求 Rizom 大脑版本至少为 0.2.0-alpha.769 且开启 Drive 功能，部分高级功能如语义搜索和发布需要0.2.0-alpha.931 或更高版本。它仅同步笔记和图片，不处理 Obsidian 画布（Canvas）或自定义文件夹内的笔记，这些内容将保留在本地仓库中。若你依赖复杂的本地文件夹结构或画布功能，此插件可能无法满足需求，建议评估后再安装。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


