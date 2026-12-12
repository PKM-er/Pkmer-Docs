---
uid: 1796981844777005
title: "Obsidian 插件：Attachments Outside Vault"
tags: ["文件管理", "图片与PDF", "效率工具", "obsidian插件"]
description: "将粘贴或拖入的附件保存到仓库外的文件夹，插入 file:/// 链接，检查失效链接，并将它们移回仓库。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Attachments Outside Vault

> [!Note] 插件名片
> - 插件名称：Attachments Outside Vault
> - 插件作者：Marshall
> - 插件说明：将粘贴或拖入的附件保存到仓库外的文件夹，插入 file:/// 链接，检查失效链接，并将它们移回仓库。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zyx954/obsidian-external-attachment-file-uri)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?external-attachment-file-uri)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zyx954/obsidian-external-attachment-file-uri/master/README.md)



## 概述

Attachments Outside Vault 将粘贴或拖入笔记的大文件直接保存至库外指定文件夹，并插入 `file:///` 链接。核心功能是让大型二进制文件不占用库空间，同时保持笔记内的引用完整性。图片会以嵌入形式显示，其他文件则生成普通链接，确保库结构轻量且整洁。

典型场景包括处理大型设计稿或视频素材。例如，在撰写项目文档时，直接拖入 500MB 的视频文件，插件会将其存至外部硬盘并生成链接，避免库体积膨胀。另一场景是管理大量截图，图片自动嵌入显示，点击即可在默认应用中打开，无需手动管理文件路径。

相比同类插件，它提供“移入库”功能，可将外部附件安全移回库内并自动重写链接。移动前会检查其他笔记是否引用该文件，若存在引用则仅复制而不删除原文件，防止断链。此外，它支持检测当前笔记中指向已删除文件的失效链接，帮助用户维护引用健康。

需注意，`file:///` 链接为绝对路径，文件夹移动或更换电脑后可能失效。该插件仅限桌面端使用，移动端无法打开这些链接。若需频繁跨设备同步或依赖移动端查看附件，此插件不适用。设置时需指定库外绝对路径，未配置前插件不生效。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


