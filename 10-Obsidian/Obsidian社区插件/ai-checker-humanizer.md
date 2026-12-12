---
uid: 1796981843959001
title: "Obsidian 插件：AI Checker Humanizer"
tags: ["自动化与AI", "文字处理", "编辑工具", "obsidian插件"]
description: "检查选中文本是否存在 AI 写作痕迹，并使用你的 AI Checker Humanizer API 密钥将其改写得更自然。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AI Checker Humanizer

> [!Note] 插件名片
> - 插件名称：AI Checker Humanizer
> - 插件作者：Super Lede
> - 插件说明：检查选中文本是否存在 AI 写作痕迹，并使用你的 AI Checker Humanizer API 密钥将其改写得更自然。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文字处理', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/supertj/aicheckerhumanizer-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ai-checker-humanizer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/supertj/aicheckerhumanizer-obsidian/master/README.md)



## 概述

AI Checker Humanizer 允许用户在 Obsidian 中直接检测选中文本是否由 AI 生成，并一键将其重写为更自然的表达。核心功能包括发送选区至 API 获取0 到 100 的 AI 评分及标签，或调用重写接口替换原文。插件支持在笔记中直接高亮疑似 AI 生成的句子，并提供查看 API 余额和清除高亮的命令，所有操作均可通过命令面板或右键菜单触发，无需额外配置快捷键。

典型场景包括学术写作或内容创作前的自查。例如，当你完成一段英文草稿后，选中它进行检测，若评分显示“Likely AI-written”，插件会标红具体句子；随后使用“Humanize”功能，选择“Academic”模式和“Medium”强度，插件会将原文替换为更地道的表述，且支持撤销恢复。另一场景是快速改写摘要，若重写过程中笔记内容发生变化，结果会自动存入剪贴板，避免数据丢失。

相比其他仅做检测或仅做重写的工具，该插件将两者结合，并在英文重写后自动进行二次检测，若结果仍被判定为 AI 风格则保留原文且不扣费，确保重写质量。它支持多种重写风格如学术、休闲等，并允许调节改写力度。此外，插件明确区分了检测与重写的计费逻辑，检测按词计费，重写按块计费，且短块有最低计费标准，帮助用户预估成本。

使用前需注意，检测需满足最低字数要求（英文 150 词，西/葡/法 200 词），且单次检测上限 10,000 词，重写上限 3,000 词。该插件依赖外部 API 服务，需注册账号并购买预付信用点，试用期仅提供 5,000 积分。它不适合处理非英语、西班牙语、葡萄牙语或法语的文本，也不适用于完全离线或无需云端处理的场景。若你的笔记内容高度敏感且无法接受文本发送至第三方服务器，则不应使用此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


