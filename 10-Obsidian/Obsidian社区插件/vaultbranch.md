---
uid: 1796981894882000
title: "Obsidian 插件：VaultBranch"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "管理仓库中的 Git 变更，浏览提交图，恢复暂存区，并解决冲突。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：VaultBranch

> [!Note] 插件名片
> - 插件名称：VaultBranch
> - 插件作者：crli-idea
> - 插件说明：管理仓库中的 Git 变更，浏览提交图，恢复暂存区，并解决冲突。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/crli-idea/VaultBranch)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vaultbranch)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/crli-idea/VaultBranch/master/README.md)



## 概述

VaultBranch 将 Git 版本控制深度集成到 Obsidian 中，让你无需切换窗口即可管理笔记库的代码变更。它提供侧边栏界面，支持浏览修改、暂存文件、提交记录以及拉取和推送远程仓库。核心功能在于可视化的差异对比，允许你在并排视图中直接编辑文本，并支持单独恢复特定代码块，让版本管理变得直观且高效。

想象一下，当你修改了一篇长文档后，想确认具体改动内容，VaultBranch 能即时展示新旧版本对比，你可以直接在其中修正错误并保存。或者，当你误删了重要段落，可以通过文件历史功能快速定位到之前的提交，甚至利用 Stash 功能临时保存当前未提交的更改，稍后再恢复或应用，避免工作丢失。

相比其他插件，VaultBranch 的特色在于对冲突解决的深度支持。它提供原生双栏对比界面，允许你逐块选择保留本地或远程更改，甚至合并两者，并支持撤销操作。此外，它还具备图片对比功能，支持缩放和平移查看图像差异，以及可调整的提交图视图，能清晰展示分支合并关系，这些细节处理让它在复杂场景下更具实用性。

使用前请注意，该插件仅支持桌面端，且要求系统已安装 Git 并将笔记库初始化为 Git 仓库。它通过调用本地 Git 命令工作，依赖你本地的 Git 配置进行身份验证。如果你不需要 Git 版本控制，或者主要使用移动端同步笔记，此插件可能不适合你。此外，虽然它提供了强大的编辑能力，但操作逻辑仍遵循 Git 标准，初学者可能需要一定的 Git 基础才能完全发挥其效能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


