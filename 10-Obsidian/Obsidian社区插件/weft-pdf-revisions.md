---
uid: 1796981895608000
title: "Obsidian 插件：Weft PDF Revisions"
tags: ["图片与PDF", "第三方工具集成", "编辑工具", "obsidian插件"]
description: "用 Weft 把仓库里可编辑的 reMarkable 手写内容带进修订版 PDF。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Weft PDF Revisions

> [!Note] 插件名片
> - 插件名称：Weft PDF Revisions
> - 插件作者：Dex Devlon
> - 插件说明：用 Weft 把仓库里可编辑的 reMarkable 手写内容带进修订版 PDF。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['图片与PDF', '第三方工具集成', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bxff/weft-pdf-revisions)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?weft-pdf-revisions)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bxff/weft-pdf-revisions/master/README.md)



## 概述

Weft PDF Revisions 旨在解决将 reMarkable 手写笔记同步至 PDF 时的版本管理难题。其核心功能是从 Obsidian 库中选取修订版 PDF，通过右键菜单调用“Carry handwriting from Weft”，自动将原始文件中的手写内容迁移至新文档。该插件能智能识别两份草稿中完全匹配的页面，即使页面顺序发生调整，也能准确保留对应的手写笔迹，确保修订过程中的内容完整性。

典型使用场景包括对长篇 PDF 进行排版优化或内容微调。例如，当你调整了文档的章节顺序或修改了某页的文本布局后，无需重新手写所有内容。只需在新 PDF 上执行迁移操作，插件会自动匹配未变动的页面并保留原有手写。若某页内容发生实质改变，你可以通过“Review”功能手动指定手写内容的目标位置，从而在保持笔记连续性的同时适应新的页面结构。

相比常规的手动复制粘贴或截图替换，该插件的最大特色在于其自动匹配机制。它不仅能处理页面重排，还能在保存新草稿时锁定匹配结果，避免重复劳动。此外，原始文件始终保留在 Weft 中，不会因操作而被覆盖或破坏，提供了安全的数据备份机制。这种“非破坏性”的修订流程，使得用户可以在多个版本间灵活切换，而无需担心丢失原始手写数据。

使用前需注意，该插件依赖 Weft 的 API 密钥及中继服务，首次使用需在 Weft 设置中创建密钥并关联。每次比较和保存操作都会将选定的 PDF 发送至中继服务器，因此需关注隐私政策。此外，单个 PDF 文件大小限制在 32 MiB 以内，页数不超过 650 页。它不适合需要完全离线处理、对数据隐私有极高要求且无法接受云端传输的用户，也不适用于超大体积或超长篇幅的文档处理需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


