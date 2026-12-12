---
uid: 1796981879310000
title: "Obsidian 插件：Property Date Format"
tags: ["日历与时间", "界面优化", "编辑工具", "obsidian插件"]
description: "在属性中按你喜欢的格式显示和输入日期（如 DD.MM.YYYY、24小时制等），不受系统语言影响。笔记中仍保留标准值。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Property Date Format

> [!Note] 插件名片
> - 插件名称：Property Date Format
> - 插件作者：prometheus-maker
> - 插件说明：在属性中按你喜欢的格式显示和输入日期（如 DD.MM.YYYY、24小时制等），不受系统语言影响。笔记中仍保留标准值。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['日历与时间', '界面优化', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/prometheus-maker/property-date-format)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?property-date-format)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/prometheus-maker/property-date-format/master/README.md)



## 概述

Property Date Format 解决了 Obsidian 属性面板中日期显示格式受操作系统语言限制的问题。它允许用户独立于系统设置，自定义属性的日期和时间显示样式，例如从美式格式切换为欧式格式。该插件仅改变视觉呈现，笔记底层仍保留标准的 ISO 格式，确保与 Bases、Dataview 等插件的兼容性不受影响。

典型场景包括：当你的系统语言为美式英语，但习惯使用 `DD.MM.YYYY` 格式时，插件可让日期显示为 `09.03.2026 14:05` 而非 `03/09/2026, 02:05 PM`。此外，在 Bases 表格中查看或编辑日期时，也能保持统一的自定义格式，避免频繁在脑中转换日期顺序带来的认知负担。

相比其他同类工具，该插件支持直接输入自定义格式。你可以直接键入 `24.12.2026`，插件会自动将其转换为标准值保存；若输入无效日期（如 `31.02.2026`），字段会显示红色下划线并阻止保存，按 Esc 即可恢复原值。它支持 Moment.js 格式字符串，提供丰富的预设选项，并兼容24 小时制时间显示。

需要注意的是，由于 Obsidian 未提供属性编辑器的公开 API，该插件通过 CSS 类名定位输入框实现功能。这意味着未来的 Obsidian 更新可能导致插件失效，需关注版本兼容性。目前仅在桌面端 Linux 环境经过测试，移动端尚未验证。如果你需要修改底层数据存储格式，或依赖移动端使用此功能，此插件可能不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


