---
uid: 1796981843263000
title: "Obsidian 插件：1C (BSL) Language Support"
tags: ["编程与脚本", "编辑工具", "文字处理", "obsidian插件"]
description: "1C (BSL) 语言支持：为 Obsidian 中的 Markdown 文件提供 1C (BSL) 语法支持。此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：1C (BSL) Language Support

> [!Note] 插件名片
> - 插件名称：1C (BSL) Language Support
> - 插件作者：Sanal Tserenov
> - 插件说明：1C (BSL) 语言支持：为 Obsidian 中的 Markdown 文件提供 1C (BSL) 语法支持。此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编程与脚本', '编辑工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sanal/obsidian-onec-syntax-highlight)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?onec-syntax-highlight)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sanal/obsidian-onec-syntax-highlight/master/README.md)



## 概述

1C (BSL) Language Support 专为在 Obsidian 中编写 1C:Enterprise 内置语言（BSL）代码的笔记用户设计。它核心解决了 Markdown 文件中 BSL 代码块缺乏语法高亮的问题，无论是阅读模式还是编辑界面，都能让代码结构清晰可见。该插件支持通过 `1c`、`bsl` 或 `os` 标签识别代码块，并依据参考语法模型对关键字、全局方法、平台类型、字符串、日期字面量、注释以及预处理器指令等进行精准着色，确保代码阅读体验接近专业 IDE。

典型使用场景包括记录 1C 开发笔记或维护代码片段库。例如，当你粘贴一段包含 `Если`/`If` 逻辑判断、`Сообщить` 函数调用及 `#Если Сервер Тогда` 预处理指令的代码时，插件会自动区分俄语和英语关键字、高亮显示 `Истина`/`Ложь` 等布尔值，并正确解析多行字符串中的 `|` 续行符。另一个例子是编写包含 `&НаСервере` 注解和 `Процедура` 声明的函数定义，插件能准确高亮函数名及其参数，帮助快速定位代码逻辑。

相比通用的代码高亮方案，该插件的特色在于对 1C 语言特性的深度适配。它不仅支持俄语和英语双语关键字（如 `КонецЕсли`/`EndIf`），还特别处理了 1C 特有的平台类型（如 `Массив`、`Запрос`）和全局上下文方法。其令牌模型严格匹配参考的 1c-syntax 语法，能够识别 `//` 和 `/* ... */` 两种注释风格，以及复杂的字符串转义规则，使得高亮效果在编辑和阅读模式下保持一致，避免了通用高亮器可能出现的误判。

需要注意的是，该插件由 AI 辅助生成，尚未经过彻底的人工审查和全面测试，仍属于开发中的作品，可能存在未知 Bug，用户需自行承担使用风险。此外，它仅针对 BSL 语言，不适用于其他编程语言的高亮需求。如果笔记是在启用插件前打开的，可能需要重新打开才能看到高亮效果。建议定期关注插件更新，并在发现问题时积极反馈，以确保最佳使用体验。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


