---
uid: 1796981865091000
title: "Obsidian 插件：mdbase"
tags: ["数据处理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "通过 mdbase Connect 编辑 mdbase 类型并镜像托管的集合。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：mdbase

> [!Note] 插件名片
> - 插件名称：mdbase
> - 插件作者：Callum Alpass
> - 插件说明：通过 mdbase Connect 编辑 mdbase 类型并镜像托管的集合。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['数据处理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mdbase-dev/mdbase-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mdbase-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mdbase-dev/mdbase-obsidian/master/README.md)



## 概述

mdbase 插件旨在解决 Obsidian 笔记库在多设备间同步以及结构化数据管理的问题。它核心功能包括将本地库与 mdbase 云端同步，并允许用户为笔记定义“类型”，通过表单或 YAML 设定属性规则。插件能在笔记打开或保存时自动校验内容是否符合类型规范，并提供一键修复常见格式错误的能力，让笔记管理从自由文本转向结构化数据。

典型场景包括跨设备工作流与任务管理。例如，你可以在电脑上编辑笔记，通过插件自动同步到手机端的 TaskNotes 应用，无需在手机上额外安装同步工具。另一个例子是建立个人知识库，当你输入 `@` 符号时，插件能根据预设类型快速创建并链接新笔记，如“人物”或“书籍”，同时自动填充必要属性，极大提升笔记间的关联效率。

相比其他同步插件，mdbase 的特色在于其内置的类型系统与离线校验能力。即使没有网络或账户，类型定义和笔记校验功能依然可用，只有同步功能需要登录。此外，它支持在笔记中通过 `@` 符号直接创建并链接新笔记，且冲突处理机制会保留双方版本供用户手动合并，避免数据丢失。这种将数据验证与同步结合的设计，使其更适合需要严格数据结构的用户。

使用前需注意，同步功能依赖 mdbase 账户，且目前 iOS 设备暂不支持插件内同步，iPhone用户需依赖其他设备同步后通过云端访问。此外，若你的需求仅是简单的文件备份，而不需要笔记类型定义、属性校验或结构化链接功能，那么此插件可能过于复杂，普通的文件同步工具或 Git 方案可能更轻量且适合。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


