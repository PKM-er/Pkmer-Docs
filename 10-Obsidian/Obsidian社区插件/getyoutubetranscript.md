---
uid: 1796981896763000
title: "Obsidian 插件：YouTube Transcript"
tags: ["第三方工具集成", "多媒体", "文字处理", "obsidian插件"]
description: "把 YouTube 视频的转录文本插入到笔记里，或者直接基于它新建一篇笔记。需要用到 getyoutubetranscript.com 的 API 密钥。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：YouTube Transcript

> [!Note] 插件名片
> - 插件名称：YouTube Transcript
> - 插件作者：Deepak Pant
> - 插件说明：把 YouTube 视频的转录文本插入到笔记里，或者直接基于它新建一篇笔记。需要用到 getyoutubetranscript.com 的 API 密钥。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '多媒体', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tubeagentkit/youtube-transcript-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?getyoutubetranscript)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tubeagentkit/youtube-transcript-obsidian/master/README.md)



## 概述

YouTube Transcript 插件的核心功能是将 YouTube 视频的逐字稿直接插入当前笔记，或一键生成包含元数据的新笔记。它通过调用 getyoutubetranscript.com 的 API，帮你快速把视频内容转化为可编辑的文本，省去了手动复制字幕或寻找第三方转录工具的麻烦。

典型场景包括：在整理视频笔记时，选中视频链接执行“插入转录”，链接会被替换为完整文字，方便直接引用；或者在收集资料时，使用“从转录创建笔记”功能，自动生成带有标题、来源频道、语言等属性标签的新文件，并自动保存到指定文件夹，极大提升了知识管理的效率。

相比其他同类插件，该工具支持自定义字幕语言代码（如 en、ja），并可选开启时间戳功能，为每一行文字添加可点击的时间点，方便回溯视频原声。此外，它具备智能防覆盖机制，当同名笔记已存在时会自动递增文件名（如 Title 2.md），确保原有数据不被意外修改。

使用前需注意，该插件依赖第三方 API服务，需注册账号获取密钥，且每次成功获取转录消耗 1 点信用额度，超出免费额度需付费。它会将视频链接和 API 密钥发送至服务器，因此不适合对隐私极度敏感或完全离线使用的场景。另外，转录文本由视频上传者提供，应视为不可信内容，使用前需自行核实准确性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


