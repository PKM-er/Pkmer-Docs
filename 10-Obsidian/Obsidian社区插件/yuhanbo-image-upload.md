---
uid: 1796981896886000
title: "Obsidian 插件：yuhanbo-image-upload"
tags: ["图片与PDF", "文件管理", "效率工具", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：yuhanbo-image-upload

> [!Note] 插件名片
> - 插件名称：yuhanbo-image-upload
> - 插件作者：余汉波
> - 插件说明：
> - 插件分类：['图片与PDF', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yuhanbo758/obsidian-yuhanbo-image_upload)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?yuhanbo-image-upload)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yuhanbo758/obsidian-yuhanbo-image_upload/master/README.md)



## 概述

yuhanbo-image-upload 是一款旨在解决 Obsidian 笔记中本地图片链接失效问题的自动上传工具。其核心功能是当你在笔记中粘贴图片、右键选择图片或通过命令批量处理时，插件会自动调用 PicGo、PicList 或 PicGo-Core 将图片上传至指定的图床服务，并即时将笔记中的本地文件引用替换为稳定的网络 URL。这一机制确保了笔记在跨设备同步或分享时，图片依然可正常显示，避免了因本地路径变更导致的“死链”困扰。

在日常写作中，该插件能显著提升效率。例如，当你从网页复制截图并直接粘贴到 Obsidian 时，插件会在后台静默完成上传和链接替换，无需手动保存再上传；或者当你整理一篇包含大量本地截图的长文时，只需执行“上传所有图片”命令，插件便会遍历文档，将所有本地嵌入图片一次性转为网络链接，且支持保留原有网络图片不重复上传。此外，你还可以通过 YAML frontmatter 在特定文件中禁用自动上传，灵活控制行为。

相较于同类插件，该版本作为桌面端 Fork提供了更稳定的本地服务集成能力。它深度适配 PicGo 和 PicList 的本地服务端口，支持通过 URL 参数指定不同的图床配置，方便在多库环境中切换上传目标。此外，它引入了“替换其他笔记中图片”的功能，允许将已上传的图片链接同步更新到引用同一附件的其他笔记中，解决了多文档引用同一本地图片时的链接一致性问题，这是许多基础上传插件所不具备的细节优化。

使用前需确保已正确安装并配置 PicGo 或 PicList 本地服务，且插件仅支持 Windows 和 macOS 桌面端环境。需要注意的是，图片数据会经由本地服务发送至你配置的第三方图床，因此请自行评估所选图床的隐私政策与费用。如果你主要依赖 Obsidian 自带的本地附件同步功能，且不需要将图片托管到外部网络，或者你的工作流完全基于离线环境，那么这款插件可能并不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


