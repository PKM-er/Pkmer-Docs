---
uid: 1796981858074007
title: "Obsidian 插件：Insert Bible Passage"
tags: ["搜索与排序", "文字处理", "效率工具", "obsidian插件"]
description: "在仓库中按经文引用或关键词搜索圣经，然后将经文以纯文本、引用块或逐节形式插入到光标处。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Insert Bible Passage

> [!Note] 插件名片
> - 插件名称：Insert Bible Passage
> - 插件作者：Joseph Louthan
> - 插件说明：在仓库中按经文引用或关键词搜索圣经，然后将经文以纯文本、引用块或逐节形式插入到光标处。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['搜索与排序', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/joelouthan/obsidian-insert-bible-passage)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?insert-bible-passage)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/joelouthan/obsidian-insert-bible-passage/master/README.md)



## 概述

Insert Bible Passage 允许你在笔记中直接搜索并插入圣经经文，无需离开当前页面。它支持通过章节引用（如 John 3:16）或关键词（如 "loved the world"）进行检索，并将结果以纯文本、引用块或逐节显示三种格式插入光标处。所有操作均离线完成，插件直接读取你仓库中已有的圣经文件，不连接任何服务器，确保数据隐私与使用自由。

典型场景包括在撰写神学笔记或讲章时快速引用特定经文。例如，输入 `Rom 8:38-9:2` 可跨章节引用罗马书片段，插件会自动处理章节转换；或者输入 `faith hope love` 即可找到包含这些词汇的经文，且按词序匹配度排序。若选中一段已写好的经文引用列表，运行命令后，插件会将其替换为格式化好的完整经文，极大提升编辑效率。

相比其他插件，其特色在于对复杂引用格式的精准解析，支持缩写、不同分隔符及多经文列表。它还能自动清理从 BibleGateway 导入时产生的 Markdown 格式错误，如粘连的标题、错误的斜体或引号，确保输出整洁。此外，插件会记忆上次选择的格式，并在圣经文件更新后几秒内自动重新索引，无需手动刷新。

使用前请确保你的仓库中已包含符合特定目录结构的圣经文件（每卷书一个文件夹，每章一个笔记），且仅支持英文书卷名和新教正典。该插件不包含任何圣经文本，因此无法用于没有本地圣经文件的用户。若引用列表中存在缺失的章节，整个列表将不会被插入。此外，它一次仅支持一种译本，且仅识别66 卷新教正典书籍，不适用于需要多译本对比或非正典书籍的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


