---
uid: 1796981846968003
title: "Obsidian 插件：Citekey Import Bridge"
tags: ["zotero", "学术与科研", "第三方工具集成", "文件管理", "obsidian插件"]
description: "接收 citekey，执行 Zotero Integration 导入，并打开导入的笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Citekey Import Bridge

> [!Note] 插件名片
> - 插件名称：Citekey Import Bridge
> - 插件作者：Yuxuan Qi
> - 插件说明：接收 citekey，执行 Zotero Integration 导入，并打开导入的笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['zotero', '学术与科研', '第三方工具集成', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/keiyuhin/zotero-obsidian-bridge)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?citekey-import-bridge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/keiyuhin/zotero-obsidian-bridge/master/README.md)



## 概述

Citekey Import Bridge 旨在消除 Zotero 与 Obsidian 之间繁琐的切换操作。它通过右键菜单直接触发 Zotero Integration 的导入功能，实现从文献管理软件到笔记应用的一键跳转。核心功能包括在 Zotero 中创建并链接 Obsidian 笔记、直接打开已关联的笔记，以及移除链接以便重新生成，彻底替代了以往手动搜索和运行命令的重复劳动。

典型场景如开始阅读新论文时，在 Zotero 右键点击文献即可在 Obsidian 中生成笔记并自动打开新标签页；阅读 PDF 时，无需返回文献库，直接在阅读器标签页或 PDF 页面右键即可调出对应笔记。若需重新生成笔记，可先移除链接再创建，模板中 `persist` 块内的自定义内容会被保留，避免数据丢失。

相比常规流程，该插件将“搜索-导入-打开”的多步操作压缩为单次右键点击，显著提升了文献管理效率。它支持在 Zotero 7 及以上版本中使用，其中 Zotero 8 引入了阅读器标签页菜单支持，而 Zotero 7 用户仍可通过 PDF 页面菜单操作。插件与 Zotero Citekey Bridge 协同工作，确保双向链接的稳定性，且仅依赖 Better BibTeX 和 Zotero Integration 两个现有插件，无需额外复杂配置。

使用前需注意，Obsidian 库名、文件夹名及导入格式名必须与 Zotero 设置完全一致，包括大小写和空格，任何不匹配都会导致失败。此外，该插件仅支持桌面端 Obsidian，移动端不可用。若 Zotero 未运行或手动导入测试失败，插件将无法正常工作。它不适合需要频繁在多个独立 PDF 附件间切换且无父项关联的场景，因为此类情况不支持右键菜单操作。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


