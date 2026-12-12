---
uid: 1796981856628000
title: "Obsidian 插件：HWP Hands"
tags: ["文字处理", "文件管理", "第三方工具集成", "obsidian插件"]
description: "通过内置的 RHWP 引擎，在本地打开并编辑 HWP 和 HWPX 文档，同时向其他插件提供带版本控制的文档 API。- 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：HWP Hands

> [!Note] 插件名片
> - 插件名称：HWP Hands
> - 插件作者：everydaymind
> - 插件说明：通过内置的 RHWP 引擎，在本地打开并编辑 HWP 和 HWPX 文档，同时向其他插件提供带版本控制的文档 API。- 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文字处理', '文件管理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/everydaymind/obsidian-hwp-hands)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?hwp-hands)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/everydaymind/obsidian-hwp-hands/master/README.md)



## 概述

HWP Hands 允许在 Obsidian 桌面端直接打开、编辑并保存韩文 HWP 和 HWPX 文档。它内置 RHWP WebAssembly 引擎，所有解析、排版和保存均在本地完成，数据不离开电脑。你可以直接在页面正文、表格单元格和表单字段中打字，编辑段落与字符格式、插入表格、执行查找替换，以及跨段落、章节和单元格块应用格式。通过命令面板还能新建 HWPX 文档，并支持将文档另存为 .hwp 或 .hwpx 格式。

典型场景包括处理韩文办公文档和建立可检索的文档库。例如，你可以直接打开一份韩文报告，修改其中的表格数据并调整段落格式，无需切换到外部软件。另一个场景是利用可选的 Markdown 索引功能，插件会生成包含正文、嵌套表格、页眉页脚等内容的 .index.md 文件，方便你在 Obsidian 中通过全文搜索快速定位 HWP 文档中的特定内容，且编辑索引不会影响原始文档。

相比仅能预览或转换的同类插件，HWP Hands 提供了真正的双向编辑能力，并具备完善的安全机制。每次保存前会自动备份原始文件（保留最近三份），未保存的编辑会记录日志并在重启后恢复，外部文件变更不会覆盖你的未保存内容。此外，它暴露了版本化的文档 API，允许其他插件以事务方式读写文档，且写入操作必须指定预期版本号，防止并发冲突。插件还支持 AI Agent 工具接口，默认仅开放读取权限，编辑和保存权限需手动开启并经过宿主插件审批。

使用前请注意，该插件仅限桌面端使用，且并非所有 HWP/HWPX 特性都支持编辑，部分功能仅能保留，页面外观取决于你电脑安装的字体。如果你需要处理非韩文文档、仅做只读预览、或希望在移动端使用，此插件并不适合。对于重要文档，建议保留独立备份，因为虽然插件有内部备份机制，但仍无法保证所有复杂格式的完美还原。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


