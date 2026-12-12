---
uid: 1796981857209000
title: "Obsidian 插件：image-s3-upload"
tags: ["图片与PDF", "第三方工具集成", "文件管理", "obsidian插件"]
description: "将剪贴板、本地及远程图片直接上传至 S3 兼容存储——此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：image-s3-upload

> [!Note] 插件名片
> - 插件名称：image-s3-upload
> - 插件作者：Hardy
> - 插件说明：将剪贴板、本地及远程图片直接上传至 S3 兼容存储——此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '第三方工具集成', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jkoor/obsidian-image-s3-upload-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?image-s-three-upload)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jkoor/obsidian-image-s3-upload-plugin/master/README.md)



## 概述

image-s3-upload 旨在解决 Obsidian 笔记中图片存储与分享的问题，允许用户将剪贴板截图、本地文件或远程网络图片直接上传至 AWS S3 或兼容的对象存储服务。核心功能包括自动替换笔记中的图片引用为稳定的公网 URL，支持粘贴、拖拽及批量处理当前笔记内的所有图片，无需依赖 PicGo 等桌面辅助工具或自建上传服务器，实现了从本地到云端的无缝迁移。

典型场景如撰写技术文档时，直接粘贴截图即可自动上传并插入链接，避免本地附件体积过大；或在整理旧笔记时，通过“上传此笔记中的所有图片”功能，一键将分散的本地引用统一转为云端链接，方便跨设备同步或发布到支持外链的平台。对于需要频繁分享含图笔记的用户，该插件能显著简化发布流程，确保接收者能直接查看图片。

相比同类插件，其特色在于对 S3 兼容服务的广泛支持及精细的安全控制。它提供了连接测试功能以验证上传与公网访问的独立性，并支持通过 Frontmatter 在单篇笔记中禁用自动上传。此外，插件具备“上传后删除源文件”的高级选项，会在严格检查引用完整性后才将本地文件移入回收站，兼顾了存储清理与数据安全，适合对隐私和链接稳定性有较高要求的用户。

使用前需注意，密钥以明文形式存储在插件配置文件中，建议仅授予最小权限的专用密钥，并避免将包含密钥的配置文件同步至公开备份。该插件不适合无法访问 S3 兼容服务或需要复杂图片处理（如压缩、格式转换）的场景。若主要使用 Canvas 等非 Markdown 格式，或依赖本地离线环境且无公网访问需求，则不建议安装。移动端使用需确保网络可达性，且部分系统行为可能需要额外测试验证。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


