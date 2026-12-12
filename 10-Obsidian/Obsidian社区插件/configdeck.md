---
uid: 1796981847953000
title: "Obsidian 插件：ConfigDeck"
tags: ["备份与恢复", "安全与隐私", "效率工具", "obsidian插件"]
description: "记录你的插件都在干什么，切换插件配置，清理 API 密钥，预览差异并跨仓库恢复可移植的配置快照。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ConfigDeck

> [!Note] 插件名片
> - 插件名称：ConfigDeck
> - 插件作者：fjordor-dev
> - 插件说明：记录你的插件都在干什么，切换插件配置，清理 API 密钥，预览差异并跨仓库恢复可移植的配置快照。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '安全与隐私', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fjordor-dev/configdeck)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?configdeck)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fjordor-dev/configdeck/master/README.md)



## 概述

ConfigDeck 旨在解决 Obsidian 插件配置杂乱、敏感信息泄露及跨库迁移困难的问题。它提供插件目录浏览功能，允许用户为已安装的社区插件添加个人备注和标签，并直接查看 data.json 文件，同时自动屏蔽 API 密钥等敏感字段。此外，它支持将核心设置、快捷键、CSS 片段及插件清单打包为可移植的 JSON 快照，实现配置的一键备份与恢复。

典型场景包括多设备同步与场景切换。例如，你可以创建“写作模式”和“最小化移动模式”等快速配置文件，在不同设备间一键切换启用的插件组合，保持 ConfigDeck 始终活跃以管理状态。另一个场景是向新库导入配置时，通过差异预览功能清晰看到哪些设置将被更改，避免误操作覆盖现有重要数据，确保迁移过程透明可控。

相比同类插件，ConfigDeck 的特色在于其内置的敏感信息清洗与差异预览机制。在导出快照时，它会自动识别并遮蔽 apiKey、token 等敏感字段，防止隐私泄露；在导入前提供详细的 Diff 视图，并支持通过 obsidian:// 链接直接跳转至缺失插件页面。这种“先预览、后导入”且具备自动回滚能力的流程，显著提升了配置管理的安全性与灵活性。

使用前需注意，该插件主要面向需要频繁调整插件组合或进行多库配置同步的用户。如果你仅使用少量固定插件，且对配置备份无特殊需求，可能无需安装。此外，虽然它支持移动端适配，但核心功能仍侧重于本地配置文件的深度管理，而非云端同步或插件自动更新，不适合期望完全自动化云端管理的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


