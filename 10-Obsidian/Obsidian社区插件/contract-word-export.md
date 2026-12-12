---
uid: 1796981848137004
title: "Obsidian 插件：Contract Word Export"
tags: ["文字处理", "样式与美化", "文件管理", "obsidian插件"]
description: "将笔记导出为 Word 文档，采用中文合同排版：A4 纸张、仿宋和 Times New Roman 字体、封面页及页码。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Contract Word Export

> [!Note] 插件名片
> - 插件名称：Contract Word Export
> - 插件作者：kevinsong0
> - 插件说明：将笔记导出为 Word 文档，采用中文合同排版：A4 纸张、仿宋和 Times New Roman 字体、封面页及页码。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文字处理', '样式与美化', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kevinsong0/contract-word-export)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?contract-word-export)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kevinsong0/contract-word-export/master/README.md)



## 概述

Contract Word Export 专为解决 Obsidian 笔记向 Word 文档转换时的格式错乱问题而设计，核心功能是生成符合中国合同排版规范（6.0 版式）的 .docx 文件。它内置了 A4 纸张、特定页边距、方正仿宋与 Times New Roman 字体组合，以及 12 磅正文、18 磅行距和首行缩进等细节，确保导出的文档在视觉上直接达到正式合同的标准，无需在 Word 中二次调整基础排版。

典型场景适用于法律或商务人员起草协议。例如，你可以直接在笔记中编写《顾问服务协议》，利用插件支持的封面页功能，通过预设的 HTML 结构自动渲染出包含 Logo、密级、合同编号及甲乙双方信息的标准封面；同时，正文起始处可插入特定标记，使页码从正文开始重新计为 1，完美还原传统合同文档的页码逻辑。

相比通用导出插件，该工具无需依赖 Python 或外部转换库，完全自包含且支持移动端，保证了跨平台的一致性。其特色在于对复杂排版的深度支持，如将使用全角空格分隔的签名段落自动转换为双栏表格，支持合并单元格，并能正确解析 Wiki 链接与嵌入图片。此外，它提供了悬挂缩进等细粒度控制，让长列表或条款排版更加专业。

使用前需注意，字体名称仅写入文档而不嵌入，若打开文档的电脑未安装指定的仿宋字体，Word 会自动替换，可能导致分页变化。封面页需严格遵循五段式结构（Logo、元数据、标题、当事人、监制），缺失任一模块将导致封面失效并提示警告。该插件不适合需要嵌入字体文件、非合同类通用文档导出，或对 Word 宏有复杂交互需求的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


