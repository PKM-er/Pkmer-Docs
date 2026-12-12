---
uid: 1796981861114000
title: "Obsidian 插件：Lecture Companion"
tags: ["学习与教育", "自动化与AI", "多媒体", "第三方工具集成", "学术与科研", "obsidian插件"]
description: "用 whisper.cpp 实时本地转录课堂录音，从 Canvas LMS 拉取当天的幻灯片，再用 Ollama 生成摘要并整理到你的课程笔记里。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Lecture Companion

> [!Note] 插件名片
> - 插件名称：Lecture Companion
> - 插件作者：Tony Peonio
> - 插件说明：用 whisper.cpp 实时本地转录课堂录音，从 Canvas LMS 拉取当天的幻灯片，再用 Ollama 生成摘要并整理到你的课程笔记里。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学习与教育', '自动化与AI', '多媒体', '第三方工具集成', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tonypeonio/obsidian-lecture-companion)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?lecture-companion)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tonypeonio/obsidian-lecture-companion/master/README.md)



## 概述

Lecture Companion 专为学生设计，旨在解决课堂笔记整理繁琐的痛点。它通过本地运行的 whisper.cpp 实时转录讲座音频，并自动从 Canvas LMS 拉取当日幻灯片嵌入笔记。讲座结束后，插件调用本地 Ollama 模型生成包含时间戳引用的摘要，将录音、幻灯片和总结整合在单个 Markdown 文件中，实现从记录到复习的一站式管理。

典型场景如：在数学课上，老师讲解复杂公式时，你只需点击录制，文字便实时出现在笔记中。若中途走神，点击“Catch me up”按钮，插件会总结最近几分钟的内容并指出当前进度。课后，你可以直接点击摘要中的 `[12:34]` 时间戳，录音会立即跳转播放，方便核对细节。此外，老师提到的截止日期会自动提取并添加到课程笔记的 TODO 列表中，避免遗漏作业。

相比其他插件，Lecture Companion 强调完全本地化运行，无需 Docker 或云端服务，保护隐私且利用多核 CPU 加速转录。其特色在于深度整合 Canvas LMS，能自动匹配幻灯片页面与转录段落，实现从文字到对应幻灯片的跳转。此外，它支持在录制过程中标记“重要”或“困惑”时刻，并可选生成符合间隔重复插件格式的闪卡，让笔记具备自我复习能力。

使用前需注意，该插件依赖 Canvas LMS 账号，若学校未使用此平台则无法获取幻灯片。它主要面向需要系统化管理课程资料的用户，不适合仅需简单录音转文字或处理非 Canvas 来源课件的场景。另外，虽然转录准确率较高，但专业术语识别仍可能出错，建议定期校对关键内容。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


