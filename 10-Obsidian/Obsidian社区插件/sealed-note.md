---
uid: 1796981882939000
title: "Obsidian 插件：Sealed Note"
tags: ["安全与隐私", "编辑工具", "文件管理", "obsidian插件"]
description: "用 Obsidian 原生编辑器加密选中的笔记和内联块。支持密码、TOTP 或恢复密钥解锁——没有 keyring 文件，没有 sidecar：每篇笔记的正文里直接存着密文。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Sealed Note

> [!Note] 插件名片
> - 插件名称：Sealed Note
> - 插件作者：kaka
> - 插件说明：用 Obsidian 原生编辑器加密选中的笔记和内联块。支持密码、TOTP 或恢复密钥解锁——没有 keyring 文件，没有 sidecar：每篇笔记的正文里直接存着密文。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['安全与隐私', '编辑工具', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/njuptlzf/obsidian-sealed-note)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?sealed-note)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/njuptlzf/obsidian-sealed-note/master/README.md)



## 概述

Sealed Note 专为解决 Obsidian 中部分敏感内容的安全存储问题而设计，支持对整篇笔记、代码块或行内片段进行选择性加密。其核心机制是将密文直接嵌入笔记正文，无需生成额外的密钥文件或侧边栏数据，确保加密内容与笔记本体完全同步，既保留了原生编辑器的流畅体验，又实现了细粒度的隐私保护。

典型场景包括在普通笔记中嵌入一段加密的个人备忘，或仅对整篇包含敏感信息的日记进行锁定。例如，你可以在日常待办事项中通过 `encrypted_txt` 围栏隐藏一段私密记录，其余内容保持明文可搜索；或者右键点击某篇笔记将其就地锁定，文件名保持不变，仅正文变为不可读的密文，直到输入密码或 TOTP 动态口令解锁。

相比同类插件，Sealed Note 的最大特色在于“无侧车文件”架构与防误触机制。它不依赖独立的密钥环文件夹，而是将加密密钥包裹在笔记自身的元数据中，任何一篇笔记均可作为解锁入口。此外，插件在编辑器层面拦截了对密文区域的输入、粘贴和撤销操作，并通过视觉提示防止意外修改导致数据损坏，彻底消除了因误操作导致笔记永久无法解密的风险。

使用前需注意，虽然密码可重置，但一旦丢失恢复密钥且未设置 TOTP，数据将永久丢失，因此务必妥善备份恢复密钥。该插件不适合需要全库自动加密或频繁跨设备实时同步明文状态的用户，因为它采用按需锁定策略，且解锁状态下会生成临时影子文件以维持会话安全。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


