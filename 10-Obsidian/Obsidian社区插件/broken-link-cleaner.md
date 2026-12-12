---
uid: 1796981846075000
title: "Obsidian 插件：Broken Link Cleaner"
tags: ["模板与链接处理", "文件管理", "效率工具", "obsidian插件"]
description: "查找失效的双链，并通过审阅来修复或移除它们。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Broken Link Cleaner

> [!Note] 插件名片
> - 插件名称：Broken Link Cleaner
> - 插件作者：Atlas Creative
> - 插件说明：查找失效的双链，并通过审阅来修复或移除它们。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['模板与链接处理', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bzucker4/obsidian-broken-link-cleaner)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?broken-link-cleaner)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bzucker4/obsidian-broken-link-cleaner/master/README.md)



## 概述

Broken Link Cleaner 专注于清理笔记库中失效的 `[[wikilinks]]`，解决因重命名或删除笔记导致链接指向空白的困扰。它通过扫描 Markdown 文件，识别出无法匹配任何现有笔记的链接，并提供一个带有复选框的审查界面，让用户在确认无误后一键移除这些无效引用，从而保持知识库的整洁与链接的有效性。

想象一下，当你批量重命名了数十篇笔记后，原本指向旧标题的链接全部失效，手动修复既耗时又容易出错。此时，你可以运行该插件的全库扫描功能，在弹出的窗口中快速浏览所有断链及其所在位置。对于明显是拼写错误或轻微变形的链接，插件会建议最接近的匹配笔记并自动替换；对于确实需要删除的链接，你只需勾选即可批量清理，极大提升了维护效率。

与仅能高亮显示断链的插件不同，Broken Link Cleaner 提供了“高置信度自动修复”功能，默认阈值设为 80% 以上，能智能处理大部分因大小写或别名导致的误报。它还能识别 Frontmatter 中的别名作为有效目标，并支持忽略大小写及排除特定文件夹，这种精细化的控制使得它在处理大型或结构复杂的笔记库时表现更为稳健，减少了人工判断的负担。

需要注意的是，该插件完全在本地运行，不发送任何网络请求，隐私安全性高。但它主要面向的是“修复或移除”场景，如果你希望插件能自动创建缺失的笔记文件，或者需要复杂的链接重构逻辑，它可能无法满足需求。此外，虽然它支持自动建议，但最终的修改操作仍需用户在审查界面中确认，适合那些希望保留最终控制权、避免误删重要内容的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


