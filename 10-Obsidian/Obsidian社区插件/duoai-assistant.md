---
uid: 1796981851039000
title: "Obsidian 插件：DuoAI Assistant"
tags: ["自动化与AI", "文字处理", "第三方工具集成", "obsidian插件"]
description: "用任意兼容 OpenAI 的 LLM API 生成续写、摘要、翻译和润色文本。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：DuoAI Assistant

> [!Note] 插件名片
> - 插件名称：DuoAI Assistant
> - 插件作者：sxpwx
> - 插件说明：用任意兼容 OpenAI 的 LLM API 生成续写、摘要、翻译和润色文本。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文字处理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sxpwx/obsidian-ai-assistant)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?duoai-assistant)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sxpwx/obsidian-ai-assistant/master/README.md)



## 概述

DuoAI Assistant 允许用户接入任意自定义的大语言模型 API，直接在笔记中执行续写、总结、翻译、润色及解释等文本处理任务。它支持 OpenAI 兼容接口以及 Anthropic Claude 的原生 Messages API，用户只需配置接口地址、密钥和模型参数，即可利用外部 AI 能力增强笔记编辑体验，无需依赖特定的官方服务。

典型场景包括快速处理长文本和辅助写作。例如，选中一段外文资料后，可直接调用翻译或总结功能获取中文概要；在撰写文档时，若光标停留片刻，插件会自动生成半透明的续写建议，按默认空格键即可插入，按 Esc 键则取消，极大提升了连续写作的流畅度。

相比同类插件，DuoAI Assistant 的特色在于高度灵活的服务商预设与自动续写体验。内置了 OpenAI、DeepSeek、通义千问、Kimi、智谱 GLM 及本地 Ollama 等主流预设，配置简单。其“幽灵续写”功能允许自定义接受按键和等待延迟，且提供诊断工具帮助排查自动补全问题，适合对本地模型或特定云端模型有深度集成需求的用户。

使用前需注意，该插件需要用户自行准备有效的 API 密钥，且接口地址填写时不能包含 `/chat/completions` 等后缀，否则会导致404 错误。它不适合希望“开箱即用”、不想配置任何 API 信息的用户，也不适用于完全离线且未部署本地模型的环境。若遇到连接超时或权限错误，需检查网络代理或密钥有效性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


