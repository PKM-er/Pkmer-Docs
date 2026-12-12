---
uid: 1796981886231005
title: "Obsidian 插件：Spanish Dialogue Dash"
tags: ["文字处理", "编辑工具", "效率工具", "obsidian插件"]
description: "将连字符转换为西班牙语对话破折号（raya），并修正叙述者插入语周围的间距和标点。 - 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Spanish Dialogue Dash

> [!Note] 插件名片
> - 插件名称：Spanish Dialogue Dash
> - 插件作者：E. De Gregorio
> - 插件说明：将连字符转换为西班牙语对话破折号（raya），并修正叙述者插入语周围的间距和标点。 - 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['文字处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/coffeearmy/obsidian-spanish-dialogue)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?spanish-dialogue-dash)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/coffeearmy/obsidian-spanish-dialogue/master/README.md)



## 概述

Spanish Dialogue Dash 专为西班牙语写作设计，旨在解决手动输入对话破折号（raya）时格式混乱的问题。它核心功能是将普通的连字符自动转换为符合规范的长破折号，并智能修正对话中叙述性插入语（incisos）周围的间距与标点符号。通过遵循 correctores.es 的排版标准，该插件能确保你的西班牙语笔记在视觉上专业且符合出版级规范，让对话格式从繁琐的手动调整中解放出来。

典型使用场景包括快速起草小说或剧本对话。例如，当你输入 `-Hola` 时，它会自动变为 `—Hola`；如果在对话中间输入 `--`，也会即时转换为 `—`。另一个常见场景是处理复杂的叙述插入，比如输入 `engañando—dijo Víctor -, pero`，插件会自动将其修正为标准的 `engañando —dijo Víctor—, pero`，确保逗号位置和空格完全正确，无需手动反复检查。

相比其他通用的文本格式化插件，Spanish Dialogue Dash 具备极高的语境感知能力。它能精准识别 Markdown 列表、代码块、链接及带连字符的单词（如 `ex-novio`），并自动跳过这些内容，避免误改。此外，它提供了“Fix dialogue dashes”命令，可一次性批量修正整篇笔记或选中文本的格式错误，包括移除说话动词前多余的句号、调整逗号位置等细节，这是普通替换命令难以实现的。

使用前请注意，该插件主要服务于西班牙语写作，对非西班牙语用户无实际帮助。如果你主要使用中文、英文或其他语言的标点符号，或者你的笔记中大量使用连字符作为列表标记且不希望被干扰，建议谨慎开启“打字时转换”功能。虽然插件会保护 Markdown 列表，但频繁的自动转换可能会影响某些特定格式习惯，建议先在少量笔记中测试其设置选项，确认符合个人工作流后再全面启用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


