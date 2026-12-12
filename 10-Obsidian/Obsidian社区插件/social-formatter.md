---
uid: 1796981886152002
title: "Obsidian 插件：Social Formatter"
tags: ["发布工具", "样式与美化", "第三方工具集成", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Social Formatter

> [!Note] 插件名片
> - 插件名称：Social Formatter
> - 插件作者：spark-ai-boy
> - 插件说明：
> - 插件分类：['发布工具', '样式与美化', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/spark-ai-boy/obsidian-social-formatter)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?social-formatter)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/spark-ai-boy/obsidian-social-formatter/master/README.md)



## 概述

Social Formatter 专为解决 Obsidian 笔记向微信公众号和今日头条发布时的排版难题。它核心功能是将 Markdown 笔记一键转换为符合这两个平台阅读习惯的富文本样式。插件内置了针对微信的“经典”与“清新绿”主题，以及针对头条的“新闻”与“极简”主题。你只需选择平台与主题，预览效果后点击复制，即可将带有完整内联样式的 HTML 直接粘贴到平台编辑器中，无需手动调整格式。

典型场景适用于经常需要在 Obsidian 中撰写长文并同步到社交平台的内容创作者。例如，你可以先在 Obsidian 中用 Markdown 完成一篇技术教程的草稿，包含代码块、引用和表格。通过 Social Formatter，你可以快速将其转换为微信“经典”主题，确保代码块带有 macOS 风格的窗口栏，且段落间距、字体大小完全符合公众号的阅读规范。另一场景是发布头条文章，使用“新闻”主题可获得更紧凑、适合移动端阅读的排版效果，节省大量手动美化时间。

相比其他转换工具，Social Formatter 的最大特色是“所见即所得”的本地化处理与高度可定制性。它采用 Base64 嵌入本地图片，确保预览和复制内容不依赖本地文件路径，避免了图片丢失问题。此外，插件支持深度自定义主题，允许用户调整颜色、字体、行高、字距等细节，甚至可添加自定义 CSS 规则。所有转换、图片处理和剪贴板操作均在本地完成，无遥测数据上传，保障隐私安全。

使用前需注意，该插件主要服务于微信公众号和今日头条，不适用于其他平台。部分平台编辑器可能无法自动识别 Base64 图片，粘贴后若图片缺失需手动重新上传。外部链接在微信中可能不可点击，公式会被简化为文本，Mermaid 图表等复杂内容仅显示占位符。如果你需要发布到知乎、博客园等平台，或依赖复杂的交互式图表，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


