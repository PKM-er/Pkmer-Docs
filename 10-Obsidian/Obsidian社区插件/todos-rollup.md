---
uid: 1796981890380006
title: "Obsidian 插件：TODOs rollup"
tags: ["任务管理", "搜索与排序", "效率工具", "obsidian插件"]
description: "仓库里所有的待办事项，一站式汇总，按笔记分组，并按笔记最后更新时间排序。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TODOs rollup

> [!Note] 插件名片
> - 插件名称：TODOs rollup
> - 插件作者：david-peled
> - 插件说明：仓库里所有的待办事项，一站式汇总，按笔记分组，并按笔记最后更新时间排序。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['任务管理', '搜索与排序', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/davidpeled/Obsidian-TODOS-Rollup-Plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?todos-rollup)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/davidpeled/Obsidian-TODOS-Rollup-Plugin/master/README.md)



## 概述

TODOs rollup 将分散在库中各个笔记里的待办事项汇总到一个独立页面，解决任务碎片化难以统筹的问题。它自动扫描所有笔记，按最后更新时间将待办分组展示，并支持直接勾选完成、过滤和搜索，无需逐个打开笔记即可掌握全局进度。

典型场景包括每日晨间规划与碎片时间快速处理。例如，早上打开该页面，通过“今日”和“昨日”分组快速回顾近期修改过的任务，利用搜索栏输入 `#work` 或关键词定位特定项目；或者在通勤路上用手机查看，直接勾选已完成项，系统会实时同步状态并更新进度条，无需切换应用。

相比同类插件，其特色在于智能的时间分组逻辑，将笔记按“今天”、“昨天”、“本周更早”等层级排列，让最近关注的任务始终置顶。此外，它具备安全写入机制，在修改前校验内容一致性，防止覆盖手动编辑；同时兼容 Tasks 和 Dataview 的日期、优先级标记，能渲染富文本链接与标签，且界面自适应桌面与移动端，提供更大的触控目标。

使用前需注意，该插件仅处理 Markdown 列表格式的待办，忽略 YAML 前言和代码块内的内容。它不适合需要复杂看板视图、自动化规则或跨库同步的高级用户，也不替代专门的项目管理工具。若你偏好静态清单或仅关注单个笔记内的任务，此插件的聚合视图可能显得冗余。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


