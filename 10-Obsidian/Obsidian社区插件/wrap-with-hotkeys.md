---
uid: 1796981896441008
title: "Obsidian 插件：Wrap with Hotkeys"
tags: ["快捷键", "编辑工具", "效率工具", "obsidian插件"]
description: "给选中的文本套上自定义标签，还能在创建时直接为每个标签设置快捷键。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Wrap with Hotkeys

> [!Note] 插件名片
> - 插件名称：Wrap with Hotkeys
> - 插件作者：Omer Cooper
> - 插件说明：给选中的文本套上自定义标签，还能在创建时直接为每个标签设置快捷键。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['快捷键', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/omercooper/wrap-with-hotkeys)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?wrap-with-hotkeys)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/omercooper/wrap-with-hotkeys/master/README.md)



## 概述

Wrap with Hotkeys 允许用户自定义文本包裹标签并直接绑定快捷键，实现选中文字后一键添加或移除标记。无论是高亮、下划线还是上下标，你只需在设置中定义起止标签并指定组合键，即可在笔记中快速切换状态。这种“创建即生效”的设计，让格式化操作从繁琐的菜单点击变为肌肉记忆，大幅提升了写作时的排版效率。

想象你在撰写技术文档，需要频繁标记重点词汇。传统方式需反复打开菜单选择高亮，而使用本插件，你只需按下预设的 `Ctrl+Shift+H`，选中的文字立即被 `<mark>` 标签包裹；再次按下同一快捷键，标签随即移除。同样，若需频繁插入代码片段或特殊注释，自定义的包裹规则能让你在输入流中无缝完成格式化，无需打断思路去查找命令。

相较于同类插件，其最大特色在于配置流程的即时性与整合度。在创建新包裹规则的对话框中，你可以直接录制快捷键，且新规则保存后立即生效，无需重启应用。此外，它具备智能迁移能力，若库中已安装“Wrap with shortcuts”，首次运行会自动导入其配置，方便用户平滑过渡。所有快捷键均同步至 Obsidian 全局快捷键列表，便于统一管理。

需要注意的是，该插件通过内部接口管理快捷键，虽方便但依赖 Obsidian 特定机制，未来版本更新可能存在兼容性风险。它专注于基于标签的文本包裹，若你需要复杂的块级元素操作或依赖外部 API 的格式化功能，此插件可能无法满足需求。另外，由于快捷键占用全局资源，请避免与常用系统或应用快捷键冲突，以免误触。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


