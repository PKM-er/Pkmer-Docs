---
uid: 1796981888176000
title: "Obsidian 插件：Things Bridge"
tags: ["第三方工具集成", "任务管理", "日历与时间", "效率工具", "obsidian插件"]
description: "在笔记旁边开一个 Things 3 窗口：查看今天、即将到期的截止日期和项目，待办事项会直接链接回对应的笔记，还能快速起草并发送笔记到 Things。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Things Bridge

> [!Note] 插件名片
> - 插件名称：Things Bridge
> - 插件作者：AJ
> - 插件说明：在笔记旁边开一个 Things 3 窗口：查看今天、即将到期的截止日期和项目，待办事项会直接链接回对应的笔记，还能快速起草并发送笔记到 Things。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '任务管理', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/arangutambo/obsidian-things-bridge)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?things-bridge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/arangutambo/obsidian-things-bridge/master/README.md)



## 概述

Things Bridge 在 Obsidian 侧边栏嵌入 Things 3 任务视图，实现笔记与待办事项的双向联动。它让任务始终伴随笔记，避免承诺因笔记而搁置，同时保持 Things 作为唯一数据源。核心功能包括实时同步“今日”任务、截止日期及项目状态，并支持从笔记快速创建待办，确保任务管理不脱离写作语境。

典型场景如写作时查看当前关联的待办，或处理紧急截止事项。例如，在撰写课程笔记时，插件自动识别笔记属性，通过“发送到 Things”功能，一键将选中文本转为待办，并自动关联原笔记链接、所属项目及标签。此外，它支持设定“第一小步”作为检查清单项，帮助拆解复杂任务，让执行路径更清晰。

相比同类插件，其设计特别针对 ADHD 及自闭症人群，界面极简，无计数器或连续打卡压力，强调“单一任务聚焦”与低认知负荷。所有操作均在后台静默执行，不强制唤起 Things 应用，且支持自定义分组逻辑（如按项目、区域或标签折叠）。隐私方面，数据仅本地处理，无网络传输，且仅在窗口可见时读取数据，安全性高。

使用前需注意，侧边栏窗口功能仅限 macOS 平台，iPhone和 iPad 仅支持“发送到 Things”功能。该插件不替代 Things 本身，而是增强其与 Obsidian 的协作体验。若你主要依赖移动端管理任务，或不使用 Things 3，则此插件价值有限。此外，部分高级功能如“今晚”时间设置需配置 Things URL Token，建议提前在 Things 中启用 URL 权限。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


