---
uid: 1796981895173000
title: "Obsidian 插件：Visible Git Graph"
tags: ["图表与可视化", "第三方工具集成", "文件管理", "obsidian插件"]
description: "以提交图的形式展示仓库的 Git 历史记录，支持内联详情和文件差异对比。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Visible Git Graph

> [!Note] 插件名片
> - 插件名称：Visible Git Graph
> - 插件作者：si-xiyu
> - 插件说明：以提交图的形式展示仓库的 Git 历史记录，支持内联详情和文件差异对比。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '第三方工具集成', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/si-xiyu/obsidian-visible-git-graph)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?visible-git-graph)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/si-xiyu/obsidian-visible-git-graph/master/README.md)



## 概述

Visible Git Graph 将你的 Obsidian 仓库 Git 历史转化为交互式提交图，在侧边栏直观展示分支、标签及提交详情。它支持点击提交展开作者、日期和完整信息，并列出变更文件；点击具体文件即可在新标签页查看代码差异，包含行号、增删高亮及虚拟滚动，让追溯版本变更变得直观高效。

想象你在排查笔记中的错误，只需在插件中点击对应提交，展开详情找到可疑文件，点击后直接查看该版本的代码对比，无需切换工具。或者在回顾项目演进时，通过分支颜色区分不同开发线，快速定位特定功能引入的时间点，结合搜索功能按作者或提交哈希筛选，大幅减少手动翻阅日志的时间。

相比其他同类插件，该工具完全只读，绝不执行 commit、fetch 或 push 等写操作，也不发起任何网络请求，确保仓库安全。它具备实时刷新能力，监控 .git 目录变化并自动更新视图；针对大型仓库，超过 1000 行时仅渲染可视区域，保证流畅体验。此外，当 Git 缺失或仓库异常时，插件会明确显示错误原因和重试按钮，避免静默失败。

请注意，该插件仅限桌面端使用，且需要系统已安装 Git 并配置在 PATH 中。它不适合需要直接在 Obsidian 内执行 Git 命令（如提交或拉取）的用户，也不支持移动端。若你的仓库包含大量二进制文件或超大文本文件，差异预览可能受限，且极端复杂的分支拓扑可能在布局上存在性能风险。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


