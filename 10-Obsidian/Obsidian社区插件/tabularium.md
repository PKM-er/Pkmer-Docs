---
uid: 1796981887189001
title: "Obsidian 插件：Tabularium"
tags: ["安全与隐私", "文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "通过自托管的 Tabularium 服务器实现加密笔记同步，支持文件排序、分享以及发送至 Kindle。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Tabularium

> [!Note] 插件名片
> - 插件名称：Tabularium
> - 插件作者：Violaria
> - 插件说明：通过自托管的 Tabularium 服务器实现加密笔记同步，支持文件排序、分享以及发送至 Kindle。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['安全与隐私', '文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/violaria/Tabularium-Obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tabularium)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/violaria/Tabularium-Obsidian/master/README.md)



## 概述

Tabularium 是一款专为 Obsidian 设计的同步插件，核心功能是让你的笔记库与自托管的 Tabularium 服务器进行端到端加密同步。它解决了用户希望将数据掌握在自己手中、避免云端服务商接触明文内容的痛点。笔记在离开设备前会使用库密码进行加密，并实施路径混淆，确保服务器端无法读取任何明文内容。插件支持实时、定期或事件触发的同步模式，具备冲突处理和单篇笔记历史版本管理功能，让你在不同设备间安全地保持笔记一致。

典型使用场景包括多设备无缝切换和离线阅读准备。例如，你可以在办公室电脑上编辑笔记，回家后手机自动同步最新内容，且全程加密保护隐私；或者在整理完一系列研究资料后，利用“发送到 Kindle”功能，将选定的笔记或文件夹直接转换为 EPUB 格式发送至你的 Kindle 邮箱，方便在通勤途中离线阅读。此外，你还可以将特定笔记或文件夹生成网页链接分享给他人，当源文件更新时，分享页面也会自动同步最新内容。

相比依赖第三方云服务的同步方案，Tabularium 的最大特色是完全自托管，所有网络请求仅指向你指定的服务器地址，隐私控制权极高。它提供了独特的文件排序功能，允许你将自定义的文件资源管理器排序规则写入 `Collation.md` 文件，实现个性化浏览体验。此外，插件还内置了格式化工具栏和内部链接修复工具，帮助维护笔记库的结构完整性。界面支持中文、英文和拉丁文，适合不同语言背景的用户使用。

使用前需注意，该插件要求 Obsidian 版本在 1.13 以上，且必须拥有自建的 Tabularium 服务器账号，无法直接连接公共云服务。由于同步仅通过 Tabularium 服务器进行，隐藏文件、插件配置和主题设置不会被同步，也不支持手动配置 CouchDB 或对象存储。如果你需要完全离线使用、不想搭建服务器，或者希望同步插件和主题设置，这款插件并不适合你。此外，虽然分享功能方便，但共享链接对拥有链接的人开放，请谨慎分享敏感内容。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


