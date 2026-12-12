---
uid: 1796981892988000
title: "Obsidian 插件：Vault Health Report"
tags: ["数据处理", "数据分析", "效率工具", "obsidian插件"]
description: "揪出 frontmatter 里的“漂移”：长得像的键、几乎重复的值、混用的类型和日期格式，还有那些稀有的属性。只读模式。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Health Report

> [!Note] 插件名片
> - 插件名称：Vault Health Report
> - 插件作者：Atlas Creative
> - 插件说明：揪出 frontmatter 里的“漂移”：长得像的键、几乎重复的值、混用的类型和日期格式，还有那些稀有的属性。只读模式。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['数据处理', '数据分析', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bzucker4/obsidian-vault-health-report)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-health-report)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bzucker4/obsidian-vault-health-report/master/README.md)



## 概述

Vault Health Report 是一款专注于诊断笔记库 Frontmatter 一致性的只读插件。它通过扫描元数据，自动识别并归类各类属性漂移问题，包括大小写或分隔符不一致的相似键名、拼写错误的近似值、混合的数据类型以及混乱的日期格式。此外，它还能发现使用频率极低的罕见属性，并提供按值查找键名的功能，帮助用户快速定位那些在笔记间定义模糊或存在冲突的字段。

典型场景适用于长期积累后元数据逐渐混乱的笔记库。例如，当你发现部分笔记使用 `due-date` 而另一部分使用 `dueDate` 时，插件会将它们归为“相似键”组；或者当日期字段同时存在 `2026-11-04` 和 `Nov 4, 2026` 两种格式时，它会标记为“混合日期格式”。通过展开报告卡片，你可以直接查看具体涉及哪些笔记，甚至点击路径直接打开文件，从而精准定位需要修正的内容。

相比其他仅做简单统计的插件，其特色在于支持自定义同义词列表和拼写错误检测。你可以配置 `created` 与 `date-created` 视为同义，从而避免误报；同时，它内置了基于编辑距离的拼写检查，能捕捉如 `catagory` 这类单字符笔误。报告界面支持将结果一键复制为 Markdown 格式，方便导出存档或分享给他人协助清理，且所有操作均离线完成，无任何网络请求。

使用前需注意，该插件严格只读，不会修改任何笔记内容，仅通过元数据缓存读取 Frontmatter，不涉及正文内容。它不适合需要自动批量修复错误的场景，因为用户需手动根据报告进行编辑。若你的笔记库规模小于 20 篇，或元数据极少，可能难以触发“罕见键”检测。此外，若你依赖 Dataview 的内联字段，该插件无法识别，因为它仅关注标准 Frontmatter 区域。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


