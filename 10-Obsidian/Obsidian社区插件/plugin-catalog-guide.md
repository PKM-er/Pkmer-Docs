---
uid: 1796981892734000
title: "Obsidian 插件：Vault Catalog and Guides"
tags: ["效率工具", "文件管理", "界面优化", "obsidian插件"]
description: "在实时面板中列出已安装的插件，保持 Markdown 目录同步更新，并生成包含设置项及当前值的分步中文使用指南。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Catalog and Guides

> [!Note] 插件名片
> - 插件名称：Vault Catalog and Guides
> - 插件作者：rainydawn
> - 插件说明：在实时面板中列出已安装的插件，保持 Markdown 目录同步更新，并生成包含设置项及当前值的分步中文使用指南。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['效率工具', '文件管理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kendall051021/obsidian-plugin-catalog)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?plugin-catalog-guide)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kendall051021/obsidian-plugin-catalog/master/README.md)



## 概述

Vault Catalog and Guides 旨在解决 Obsidian 插件管理混乱的问题，通过侧边栏实时展示已安装插件列表，并自动维护一份 Markdown 格式的插件目录总览。其核心能力在于为新安装的插件自动生成结构化的中文使用指南，这些指南包含具体目标案例、分步设置说明及当前配置值，帮助用户快速上手，无需手动查阅英文文档或记忆复杂设置。

典型场景如刚安装了一个功能复杂的写作插件，插件会在几秒内检测到变化，立即在库内生成一份包含该插件所有真实命令和设置项的中文指南，你只需照着指南操作即可配置好插件。另一个场景是定期整理库，该插件会自动更新“插件目录总览”文件，清晰列出所有插件的版本、启用状态及分类，让你随时掌握库内插件全貌，无需逐个点击检查。

相比同类工具，其特色在于指南内容的“有据可依”，所有信息均提取自插件清单、真实命令注册表及设置页，绝不编造功能，且支持通过 OpenAI 兼容接口（默认 DeepSeek）将模板指南重写为更自然的中文。此外，它具备智能的文件管理策略，自动生成的指南在插件卸载时会被备份后删除，而用户手写的指南则始终保留，避免了误删风险，同时旧版命名文件会自动迁移以维持链接有效。

使用前需注意，该插件仅限桌面端使用，且生成指南时需访问网络以获取插件 README，若网络受限则降级为本地模板。它不适合需要完全离线环境或移动端同步的用户，也不适合希望完全手动控制文档格式、不希望任何自动文件写入的场景。若你依赖云同步，需注意指南文件夹可能产生冲突副本，建议定期清理备份目录。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


