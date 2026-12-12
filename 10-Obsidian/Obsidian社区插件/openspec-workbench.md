---
uid: 1796981876129007
title: "Obsidian 插件：OpenSpec Workbench"
tags: ["文件管理", "任务管理", "效率工具", "obsidian插件"]
description: "浏览、校验并归档 OpenSpec 变更，支持预览任务、规格和链接。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：OpenSpec Workbench

> [!Note] 插件名片
> - 插件名称：OpenSpec Workbench
> - 插件作者：iamshen
> - 插件说明：浏览、校验并归档 OpenSpec 变更，支持预览任务、规格和链接。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '任务管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/iamshen/openspec-workbench)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?openspec-workbench)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/iamshen/openspec-workbench/master/README.md)



## 概述

OpenSpec Workbench 是一款专为 Windows 用户设计的 Obsidian 桌面插件，旨在简化 OpenSpec 变更的管理流程。它允许用户在笔记软件内直接浏览、验证并归档 OpenSpec 提案，无需频繁切换至终端或外部工具。核心功能包括预览任务勾选状态、规范变更内容以及受影响的 Markdown 链接，确保在正式归档前能准确掌握所有改动细节，从而降低操作风险。

典型使用场景涉及日常的项目规范维护。例如，当你完成某项功能开发后，可通过命令面板查找对应提案，勾选已完成的任务项并查看预览，确认无误后执行归档操作，插件会自动同步正式规范并更新相关文档链接。若项目采用 Xrzc 索引结构，插件还能自动维护活动与归档的 README 文件，保持索引表的实时一致性，减少手动维护索引的繁琐工作。

相比其他仅做文件展示的插件，OpenSpec Workbench 深度集成了本地 OpenSpec CLI，实现了从预览到归档的闭环操作。其特色在于支持“继续更新归档文档”功能，当提案移动或索引未写完时，可补全归档说明。此外，插件在预览阶段会在系统临时目录运行 CLI 副本，结束后自动清理，既保证了操作安全性，又避免了污染主项目目录，且默认禁用 CLI 遥测，注重隐私保护。

使用前需确保系统已安装 Node.js 20.19+ 及独立的 OpenSpec CLI，且 Vault 需为包含 `openspec/` 目录的项目根目录。该插件界面为简体中文，仅支持 Windows 平台。它不适合需要跨平台同步或依赖云端协作的场景，也不适用于未遵循 OpenSpec 目录结构或无需规范化管理的普通笔记库。若 Vault 直接打开 `openspec/` 文件夹且启用 Xrzc 适配，插件会读取父项目的 `HANDOFF.MD` 等文件，用户需留意此额外权限需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


