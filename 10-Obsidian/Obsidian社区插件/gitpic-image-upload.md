---
uid: 1796981853531000
title: "Obsidian 插件：GitPic"
tags: ["图片与PDF", "第三方工具集成", "效率工具", "obsidian插件"]
description: "用 GitPic CLI 把图片上传到你的 GitHub 图床，然后在笔记里插入链接。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GitPic

> [!Note] 插件名片
> - 插件名称：GitPic
> - 插件作者：tarnish233
> - 插件说明：用 GitPic CLI 把图片上传到你的 GitHub 图床，然后在笔记里插入链接。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tarnish233/gitpic-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gitpic-image-upload)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tarnish233/gitpic-obsidian/master/README.md)



## 概述

GitPic 是一款专为 Obsidian 桌面版设计的图片管理插件，核心功能是将本地图片上传至 GitHub 公开仓库，并自动在笔记中插入公网链接。它作为 GitPic CLI 的桌面客户端，与同机上的命令行工具共享登录状态、配置及上传历史，无需额外安装 GitPic.app 或常驻后台服务，实现了从本地存储到云端托管的无缝转换。

典型使用场景包括快速分享截图与批量迁移本地附件。例如，在撰写技术文档时，你可以直接复制屏幕截图，通过命令面板一键上传并插入 Markdown 图片链接，无需先粘贴到笔记再手动替换路径。另一个场景是整理旧笔记，使用“迁移当前笔记的本地图片”功能，可以将笔记中引用的本地附件批量上传至 GitHub，并自动替换为公网链接，同时默认保留本地文件以防万一，确保数据迁移的安全性与灵活性。

相比其他图床插件，GitPic 的特色在于其深度的本地集成与精细的控制能力。它支持“上传后清理本地附件”的高级选项，且该操作具备多重安全检查，仅在确认引用已替换、索引已更新且无其他引用时才将文件移入废纸篓，避免误删。此外，插件允许用户自定义压缩、尺寸及路径模板，并与 CLI 共用配置，适合对图片存储规范有严格要求的用户，同时提供了查看上传任务与历史记录的透明化管理界面。

使用前需注意，该插件仅支持 Obsidian 桌面版，移动端无法执行上传操作，仅能查看已插入的图片。由于上传目标为 GitHub 公开仓库，所有图片均对外可见，严禁上传包含敏感信息的截图或附件。此外，插件依赖本地安装的 GitPic CLI，若未正确配置或版本过低将无法使用，且自动上传与附件清理功能默认关闭，需手动开启。不适合需要私有图床、频繁离线编辑或依赖移动端同步上传的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


