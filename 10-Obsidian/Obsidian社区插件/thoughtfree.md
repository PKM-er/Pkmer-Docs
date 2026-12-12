---
uid: 1796981888243002
title: "Obsidian 插件：ThoughtFree"
tags: ["文件管理", "模板与链接处理", "效率工具", "obsidian插件"]
description: "把你的 ThoughtFree 想法存进仓库，一个想法一条笔记，放在你指定的文件夹里。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ThoughtFree

> [!Note] 插件名片
> - 插件名称：ThoughtFree
> - 插件作者：wholenessmedia
> - 插件说明：把你的 ThoughtFree 想法存进仓库，一个想法一条笔记，放在你指定的文件夹里。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/wholenessmedia/thoughtfree-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?thoughtfree)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/wholenessmedia/thoughtfree-obsidian/master/README.md)



## 概述

ThoughtFree 插件将 ThoughtFree 应用中的想法同步至 Obsidian 仓库，实现每个想法对应一个独立笔记。它自动提取分类、标签、日期及重复规则等属性，使 Bases 和搜索功能能直接读取这些数据，并附带现成的表格视图。插件支持按分类指定存储文件夹，允许用户自定义目录结构，同时确保你在 Obsidian 中的编辑优先保留，即使源应用中的想法发生变化，本地修改也不会被覆盖。

典型场景包括整理碎片化灵感或管理长期日记。例如，当你记录一个待办事项时，插件会将其存入指定文件夹，并标记为“重复每日”，方便通过表格视图快速筛选；若你在 Obsidian 中调整了笔记标题或移动了位置，插件通过唯一 ID 识别笔记，确保后续同步不会因路径改变而失效，保持数据一致性。

相比其他同步工具，该插件强调“只读同步”与“本地优先”。它仅从 ThoughtFree 读取数据，绝不反向修改源应用，且永不删除仓库中的文件——即使想法在源端被移入回收站，笔记仅更新状态属性。此外，它支持导入照片、PDF 和语音片段，并对网页剪报内容进行安全清洗，防止潜在脚本执行，确保仓库安全。

使用前需注册 ThoughtFree 账号，且插件仅单向同步（从 ThoughtFree 到 Obsidian），不支持双向编辑。若你的需求是直接在 Obsidian 中创建新想法并回传至源应用，此插件不适用。同时，若使用其他同步服务（如 iCloud）同步仓库，需在除一台设备外的所有设备上关闭插件的同步开关，以避免冲突。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


