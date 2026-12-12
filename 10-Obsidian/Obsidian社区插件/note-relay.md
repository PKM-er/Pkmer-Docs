---
uid: 1796981871830001
title: "Obsidian 插件：Note Relay - Vault in a Browser"
tags: ["移动端优化", "界面优化", "效率工具", "导航与状态栏", "obsidian插件"]
description: "你的仓库网页版：在任意浏览器中打开，无论是在办公室还是手机上。Dataview、反向链接以及你的主题都能正常运作，因为你的仓库会渲染它们。没有任何内容会被上传。- 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note Relay - Vault in a Browser

> [!Note] 插件名片
> - 插件名称：Note Relay - Vault in a Browser
> - 插件作者：KJ Developers
> - 插件说明：你的仓库网页版：在任意浏览器中打开，无论是在办公室还是手机上。Dataview、反向链接以及你的主题都能正常运作，因为你的仓库会渲染它们。没有任何内容会被上传。- 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['移动端优化', '界面优化', '效率工具', '导航与状态栏', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kjdevelopers/note-relay-obsidian_plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-relay)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kjdevelopers/note-relay-obsidian_plugin/master/README.md)



## 概述

Note Relay 解决了 Obsidian 缺乏官方网页版导致的移动端阅读难题。它允许你在任何浏览器中直接访问并编辑本地库，核心机制是让桌面端 Obsidian 负责渲染 Dataview 查询、数学公式及主题样式，浏览器仅接收最终结果。这种设计确保了你在手机上看到的动态视图与桌面端完全一致，同时所有笔记内容均通过端到加密通道传输，绝不上传至服务器。

典型场景是在通勤路上或办公室电脑前，想快速查阅昨晚在笔记本上整理的 Dataview 任务列表。打开浏览器即可看到渲染好的表格和反向链接，无需导出静态网站。若需修改，保存操作会携带内容哈希，若桌面端同时编辑过，系统会提示冲突而非直接覆盖，有效防止数据丢失。

相比传统的“发布为网站”方案，Note Relay 的最大特色是保留了 Obsidian 的动态交互能力。Dataview 由本地引擎计算，浏览器不执行任何 JS，既安全又高效。此外，它支持标签、反向链接及单跳局部图谱，并应用经过验证的主题令牌，使浏览器视图在视觉上贴近原生体验，而非简单的 Markdown 预览。

使用前需注意，该插件目前处于私有测试阶段，需邀请制账号。阅读免费，但创建、重命名或删除笔记需付费订阅。关键限制是：你的电脑必须保持开机且插件处于激活状态，否则浏览器无法连接。因此，它不适合需要离线访问、完全云端同步或多人同时实时协作的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


