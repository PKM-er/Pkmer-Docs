---
uid: 1796981886265004
title: "Obsidian 插件：Speakflow"
tags: ["自动化与AI", "文字处理", "效率工具", "obsidian插件"]
description: "基于 Google Gemini AI 的高精度实时语音听写，直接在光标处输入。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Speakflow

> [!Note] 插件名片
> - 插件名称：Speakflow
> - 插件作者：Amir Tavakolian
> - 插件说明：基于 Google Gemini AI 的高精度实时语音听写，直接在光标处输入。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tavakoliian/speakflow)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?speakflow)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tavakoliian/speakflow/master/README.md)



## 概述

Speakflow 是一款基于 Google Gemini AI 的高精度实时语音听写插件，核心功能是将你的口语实时转换为文字并直接插入到光标位置。它摒弃了传统工具“说完再转”的滞后模式，而是边说边写，确保文字按你说话的顺序流畅出现。插件内置智能噪声过滤机制，能精准区分人声与呼吸、风声或风扇噪音，有效避免在笔记中生成“你好”或“谢谢”等无意义的幻觉文本，让听写过程更加纯净高效。

想象一下，在撰写长篇会议记录或学术笔记时，你只需保持说话，文字便会像打字机一样紧随光标出现，无需频繁停顿整理思路。若遇到需要查询资料的情况，可开启“Ask AI”模式，直接口头提问，AI 会结合你当前选中的笔记内容或整篇文档，在侧边栏以 Markdown 格式流式输出答案。这种“边写边问”的体验，让你无需离开当前笔记页面即可获取基于上下文的智能辅助，极大提升了知识整理的连贯性。

相较于同类插件，Speakflow 对多语言及右起书写系统的支持尤为出色，涵盖126 种语言，波斯语、阿拉伯语等均以原生脚本显示，绝不进行拉丁化转写。其快捷键采用物理键位映射，即使切换键盘布局也能稳定触发。此外，插件提供了从 Turbo 到 Accurate 的多种实时性档位，用户可根据网络状况和 API 限制灵活调整，平衡响应速度与转录精度，同时具备自动重试和连接预热机制，确保在复杂网络环境下依然稳定可靠。

使用前需准备有效的 Google Gemini API 密钥，且该插件仅支持桌面端使用。由于依赖云端 API，若使用免费密钥可能会遇到请求频率限制，此时建议切换至更慢的转录模式以避免报错。它不适合完全离线的环境，也不适合那些对隐私极度敏感、不允许任何语音数据上传至云端进行处理的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


