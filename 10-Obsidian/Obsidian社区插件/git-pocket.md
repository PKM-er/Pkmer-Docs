---
uid: 1796981853379009
title: "Obsidian 插件：Git Pocket"
tags: ["第三方工具集成", "备份与恢复", "移动端优化", "obsidian插件"]
description: "在电脑或手机上，轻松提交、压缩并同步你的仓库到 GitHub。基于 isomorphic-git 实现真正的 Git 操作，无需依赖 Shell。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Git Pocket

> [!Note] 插件名片
> - 插件名称：Git Pocket
> - 插件作者：deauthe
> - 插件说明：在电脑或手机上，轻松提交、压缩并同步你的仓库到 GitHub。基于 isomorphic-git 实现真正的 Git 操作，无需依赖 Shell。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '备份与恢复', '移动端优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/deauthe/obsidian-git-pocket)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?git-pocket)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/deauthe/obsidian-git-pocket/master/README.md)



## 概述

Git Pocket 专为移动端设计，让你无需依赖电脑或额外工具，直接在手机或桌面上管理 Obsidian 库的 Git 版本。它基于 isomorphic-git 实现真实的 Git 操作，支持提交、拉取和推送到 GitHub，彻底摆脱了传统方案中对 Shell 或 Node 环境的依赖。无论是 iOS 还是 Android，你都能获得与桌面端一致的版本控制体验，确保笔记数据的完整同步与历史追溯。

想象一下，你在咖啡馆用手机记录灵感后，只需点击设置页顶部的“Sync now”，插件便会自动完成提交、拉取及推送的一整套流程。若当天产生了大量琐碎修改，你可以利用“Squash day”功能，将未推送的提交按天合并，保持远程仓库历史的整洁。此外，启动时若检测到远程分支有更新，插件会明确提示合并后果，让你安心同步，避免覆盖本地未保存的编辑。

与其他仅能勉强在手机上运行的 Git 插件不同，Git Pocket 针对移动端交互做了深度优化。它提供大触控目标、粘性操作栏，并将同步简化为单一按钮，避免用户在手机上执行复杂命令序列。遇到合并冲突时，插件选择中止操作而非写入冲突标记，防止在狭窄的手机键盘上处理复杂的三方合并。这种保守策略确保了数据安全性，同时内置的 `.gitignore` 模板能自动排除易产生冲突的本地配置文件。

使用前需注意，该插件不支持子模块、LFS 或 SSH 远程，仅支持 HTTPS 加 Token 认证。Token 以明文存储在插件数据中，建议仅使用针对单一仓库的细粒度权限 Token以降低风险。此外，首次状态检查在超大库中可能较慢，且冲突无法在插件内解决，需手动处理。如果你需要频繁处理复杂的分支合并或重写已推送的历史记录，建议仍使用桌面端原生 Git 工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


