---
uid: 1796981880592003
title: "Obsidian 插件：Readplace"
tags: ["第三方工具集成", "文字处理", "效率工具", "obsidian插件"]
description: "将你在 Readplace 中保存的文章同步到仓库，生成包含全文、AI 摘要和阅读状态的 Markdown 笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Readplace

> [!Note] 插件名片
> - 插件名称：Readplace
> - 插件作者：Readplace
> - 插件说明：将你在 Readplace 中保存的文章同步到仓库，生成包含全文、AI 摘要和阅读状态的 Markdown 笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/readplace/obsidian-readplace)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?readplace)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/readplace/obsidian-readplace/master/README.md)



## 概述

Readplace 插件将你在 Readplace 账号中保存的所有文章同步到 Obsidian 库中，每篇文章生成一篇独立的 Markdown 笔记。笔记包含文章属性、AI 生成的摘要以及全文内容。插件默认每 60 分钟自动同步一次，也可手动触发，同步完成后会显示新建、更新或跳过的状态通知，方便你掌握同步进度。

典型场景如：你平时在通勤路上用 Readplace 保存技术博客或新闻，回家后打开 Obsidian 即可直接阅读已同步的全文和摘要，无需再访问网页。或者你想把长期积累的阅读素材整理成知识库，通过该插件自动归档到指定文件夹，省去手动复制粘贴的麻烦。

相比同类同步工具，Readplace 的特色在于它只同步文章正文和 AI 摘要，不涉及高亮或笔记，且采用单向同步机制，确保 Obsidian 中的修改不会回传。插件通过哈希值检测笔记是否被手动编辑，若你修改过笔记，后续同步将自动跳过，保护你的个人标注不被覆盖。此外，它不删除笔记，即使你在 Readplace 中删除文章，Obsidian 中的笔记仍会保留。

使用前需注意，该插件需要 Readplace 账号，且同步是单向的，Obsidian 中的改动无法同步回 Readplace。如果你依赖双向同步、需要同步高亮标记或希望按特定列表筛选同步内容，此插件并不适合。另外，一旦你编辑了笔记，后续到达的 AI 摘要将不再更新该笔记，需权衡是否手动编辑。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


