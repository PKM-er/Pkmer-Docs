---
uid: 1796981892293000
title: "Obsidian 插件：Unresolved Link Helper"
tags: ["模板与链接处理", "编辑工具", "效率工具", "obsidian插件"]
description: "增强 Ctrl+点击未解析链接的功能，支持别名和模板选项。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Unresolved Link Helper

> [!Note] 插件名片
> - 插件名称：Unresolved Link Helper
> - 插件作者：岛是海的疤i
> - 插件说明：增强 Ctrl+点击未解析链接的功能，支持别名和模板选项。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['模板与链接处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/miao-aa/unresolved-link-helper)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?unresolved-link-helper)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/miao-aa/unresolved-link-helper/master/README.md)



## 概述

Unresolved Link Helper 旨在优化 Obsidian 中从未解析链接创建笔记的流程。当你点击未解析的内部链接时，插件会拦截该操作并弹出配置窗口，让你预先指定新笔记的正式标题和保存文件夹。它还能自动将链接的显示文本添加为新笔记的别名，并可选择性地将源笔记中的链接更新为指向新标题，从而减少手动重命名和修改链接的繁琐步骤。

典型场景如记录人物信息：在笔记中写下 `[[小美]]`，跟随链接后在弹窗中将其正式命名为 `田中美奈子` 并指定存入“人物”文件夹。插件会自动将“小美”设为别名，若开启回写功能，原笔记中的链接也会同步更新为 `[[田中美奈子|小美]]`。这样既保留了简短的链接形式，又确保了笔记库中名称的规范统一。

相比直接创建笔记，该插件的特色在于“非破坏性合并”与“本地安全”。如果目标笔记已存在，它不会覆盖原有内容，而是仅将新别名合并到 frontmatter 中，避免数据丢失。此外，插件完全在本地运行，不发起网络请求也不收集遥测数据，适合注重隐私的用户。它还考虑了与 Templater 的兼容性，通过延迟写入别名来降低被文件夹模板覆盖的风险。

使用前需注意，插件本身不提供模板变量替换功能，若依赖 Templater 的复杂模板，需自行调整设置以防冲突。它主要解决“从链接快速创建规范笔记”的需求，不适合需要批量重命名现有笔记或复杂链接管理的场景。若你希望保持笔记命名简洁且避免重复创建同名笔记，这是一个高效且安全的辅助工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


