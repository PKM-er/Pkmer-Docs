---
uid: 1796981844234002
title: "Obsidian 插件：Ambi"
tags: ["移动端优化", "第三方工具集成", "文字处理", "obsidian插件"]
description: "边打字边用 Ambi iPhone 应用同步你的笔记，还能和别人一起写共享笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Ambi

> [!Note] 插件名片
> - 插件名称：Ambi
> - 插件作者：pxg
> - 插件说明：边打字边用 Ambi iPhone 应用同步你的笔记，还能和别人一起写共享笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['移动端优化', '第三方工具集成', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/pxg/ambi-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ambi)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/pxg/ambi-obsidian/master/README.md)



## 概述

Ambi 是一款专注于 Obsidian 与 iPhone 端 Ambi 应用之间实时同步的插件。它的核心功能是让你在任何一端输入的内容都能即时出现在另一端，并且能够自动合并双端的编辑修改。除了个人跨设备同步，它还支持将笔记分享给其他 Ambi 用户，实现多人共同编辑同一份文档，让协作写作变得像聊天一样自然。

想象一下，你在办公室用电脑撰写长篇报告，途中需要外出，可以直接拿起 iPhone 继续补充细节，回到座位时电脑上的文档已自动更新。或者，当你与同事共同维护一份项目计划时，双方可以实时看到对方的最新修改，无需反复发送文件版本，确保信息始终同步且一致。

与传统的基于 Git 的同步方案相比，Ambi 提供了更直观的即时反馈体验，无需手动执行提交或拉取操作。值得注意的是，它会将整个 Vault 同步至私有 GitHub 仓库（若未连接个人仓库则使用官方仓库），并支持通过 `.gitignore` 文件排除特定文件。虽然传输过程中数据经过加密，但并非端到端加密，且服务器代码未公开，这在隐私要求极高的场景下需加以考量。

在使用前，请确保已安装 iPhone 端的 Ambi 应用并完成账号绑定。由于该插件目前仍处于 Beta 阶段，官方强烈建议在使用期间定期备份你的 Vault。如果你依赖 Obsidian Git 插件进行自动提交，需关闭其自动功能以避免冲突标记。此外，该插件不适合那些对数据主权有极端要求、希望完全离线或拒绝云端存储敏感信息的用户，因为它必须连接 Ambi 服务器才能工作。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


