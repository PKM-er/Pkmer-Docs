---
uid: 1796981851933001
title: "Obsidian 插件：External Vault"
tags: ["文件管理", "图片与PDF", "编辑工具", "obsidian插件"]
description: "在仓库外编辑 Markdown 笔记：粘贴带有可移植相对路径的图片，将笔记及其附件移入或移出仓库，并在仓库内部链接它们。 - 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：External Vault

> [!Note] 插件名片
> - 插件名称：External Vault
> - 插件作者：tmdt5217
> - 插件说明：在仓库外编辑 Markdown 笔记：粘贴带有可移植相对路径的图片，将笔记及其附件移入或移出仓库，并在仓库内部链接它们。 - 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '图片与PDF', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tmdt5217/external-vault)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?external-vault)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tmdt5217/external-vault/master/README.md)



## 概述

External Vault 允许你在 Obsidian 中直接编辑仓库外的 Markdown 笔记，解决库外文件无法无缝融入工作流的问题。核心功能包括在库外笔记中粘贴或拖入图片时，自动将附件保存到指定的库外目录并写入正确的相对路径；同时支持笔记与附件在库内、库外之间的一键搬运，并自动重写相关链接，确保引用始终有效。

典型场景如撰写长文时，先在库外快速整理素材和截图，避免频繁切换目录；当内容成熟后，右键选择“移入 Vault”，笔记和图片会一起搬入库内，原本指向库外的链接自动变为标准的 `[[双链]]`。反之，若需将库内笔记归档或共享，也可将其移出至库外目录，保持库内整洁。

相比同类工具，该插件特色在于对“相对路径”的严格维护与双向同步。它支持富文本粘贴时仅提取图片至库外，保留文字格式；提供库内链接库外文件的红色视觉区分，点击即可预览内容而非报错。此外，具备智能索引机制，即使面对数万篇笔记也能保持毫秒级搜索响应，且删除操作会保留未引用附件并生成备份，降低误删风险。

使用前需注意，该插件会读写 Obsidian 仓库之外的文件，需确保目标目录权限正常。它不适合需要完全离线、无外部目录依赖的纯库内用户，也不支持直接编辑非 Markdown 格式文件。若你的工作流不涉及库外文件管理，或希望所有附件严格限制在库内，此插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


