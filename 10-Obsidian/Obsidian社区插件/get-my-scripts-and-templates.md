---
uid: 1796981853246005
title: "Obsidian 插件：Get My Scripts and Templates"
tags: ["模板与链接处理", "第三方工具集成", "文件管理", "obsidian插件"]
description: "从 GitHub 仓库同步模板和脚本到仓库文件夹，并在应用每个新版本前询问确认。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Get My Scripts and Templates

> [!Note] 插件名片
> - 插件名称：Get My Scripts and Templates
> - 插件作者：diogo1080
> - 插件说明：从 GitHub 仓库同步模板和脚本到仓库文件夹，并在应用每个新版本前询问确认。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['模板与链接处理', '第三方工具集成', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/diogo1080/GetMyScriptsAndTemplates)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?get-my-scripts-and-templates)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/diogo1080/GetMyScriptsAndTemplates/master/README.md)



## 概述

Get My Scripts and Templates 将你的 Obsidian 模板和脚本集中托管在 GitHub 仓库中，并自动同步到各个笔记库。它通过映射仓库文件夹与本地文件夹，在启动或定时检查时拉取最新提交。若有变更，插件会弹窗列出新增、修改或删除的文件，让你确认后再应用更新，确保模板版本在所有设备间保持一致。

典型场景适用于多设备用户或团队共享模板库。例如，你在电脑上修改了 Templater 脚本并推送到 GitHub，手机上的 Obsidian 在下次检查时便会提示更新，确认后即可同步最新逻辑。另一种情况是，你删除了仓库中废弃的模板，插件会将本地对应文件移至系统回收站，保持库内整洁。

该插件的核心特色是保护本地编辑。它记录每次写入文件的 Git blob 哈希，若你在本地修改过同步文件，弹窗会将其标记为“本地已编辑”并默认取消勾选，防止覆盖你的个性化改动。此外，它仅写入映射的指定文件夹，绝不触碰 `.obsidian` 配置目录，安全性高且无需安装 Git 客户端，支持移动端使用。

使用前需确保模板已推送到 GitHub 仓库，私有仓库需配置只读权限的个人访问令牌。该插件仅支持 GitHub 平台，且每次检查消耗 API 请求额度，频繁检查可能触及每小时 60 次请求的限制。它只负责文件同步，不会执行脚本，不适合需要实时自动运行脚本或依赖非 GitHub 代码托管服务的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


