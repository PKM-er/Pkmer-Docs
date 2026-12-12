---
uid: 1796981858051001
title: "Obsidian 插件：Inline Schema Expander"
tags: ["模板与链接处理", "编辑工具", "效率工具", "obsidian插件"]
description: "将 #case-law 这类触发标签展开为内联字段模板，光标会自动定位到第一个字段。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Inline Schema Expander

> [!Note] 插件名片
> - 插件名称：Inline Schema Expander
> - 插件作者：blursedperf
> - 插件说明：将 #case-law 这类触发标签展开为内联字段模板，光标会自动定位到第一个字段。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['模板与链接处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/blursedperf/obsidian-inline-schema-expander)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?inline-schema-expander)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/blursedperf/obsidian-inline-schema-expander/master/README.md)



## 概述

Inline Schema Expander 将标签转化为内联字段模板，解决在笔记中快速记录结构化数据并便于后续检索的问题。输入触发标签如 `#case-law` 后，插件自动生成包含法院、年份等字段的记录行，光标自动定位至首个字段，支持通过 Tab 键在字段间切换，实现类似 Logseq 的“标签即类”的高效录入体验。

典型场景如法律学习或学术写作。例如，在整理判例时，输入 `#case-law` 即可展开标准字段，快速填入 *Donoghue v Stevenson* 的法院、年份及判决理由；在撰写论文时，通过“查找条目”功能搜索关键词，可直接插入标准引注格式，无需手动核对引用细节，大幅提升写作效率。

相比同类插件，其核心特色在于完全离线运行，无任何网络请求，适合对隐私敏感或需离线使用的场景（如开卷考试）。此外，它支持将内联记录提升为独立笔记、生成可排序的 Schema 表格视图，且字段采用标准 `[key:: value]` 格式，能与 Dataview 等插件无缝兼容，数据互通性强。

使用前需注意，该插件主要服务于结构化数据录入，不适合纯自由文本笔记。若你的工作流依赖云端同步或复杂的前端交互，其离线特性可能限制部分功能。此外，虽然插件本身不联网，但需手动关闭 Obsidian 的自动更新和同步功能，以确保在考试等严格离线环境中完全无网络活动。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


