---
uid: 1796981859104000
title: "Obsidian 插件：KeyMask"
tags: ["安全与隐私", "界面优化", "效率工具", "obsidian插件"]
description: "零明文凭证保护 & 敏感密钥交互式 UI 掩码，专为 Obsidian 打造。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：KeyMask

> [!Note] 插件名片
> - 插件名称：KeyMask
> - 插件作者：Devinova Nexus
> - 插件说明：零明文凭证保护 & 敏感密钥交互式 UI 掩码，专为 Obsidian 打造。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['安全与隐私', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/devinovanexus/obsidian-keymask)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?keymask)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/devinovanexus/obsidian-keymask/master/README.md)



## 概述

KeyMask 专为在 Obsidian 中存储 API 密钥、数据库连接串等敏感凭证的用户设计，核心功能是通过 AES-256-GCM 算法对密钥进行本地加密，并在编辑器中以交互式 UI 胶囊形式展示。它确保密钥在磁盘和内存中始终保持加密状态，仅在需要时短暂解密，从而避免明文泄露至云同步、Git 历史或屏幕共享中。

典型使用场景包括日常开发笔记管理。例如，当你复制 OpenAI 或 GitHub 的 Token 粘贴进笔记时，KeyMask 会自动识别并提示加密，防止明文进入剪贴板历史；或者在远程会议共享屏幕时，笔记中的密钥显示为模糊的胶囊，只有点击并等待倒计时结束后才短暂可见，有效防止“过肩窥视”导致的隐私泄露。

相比同类插件，KeyMask 的特色在于其“零明文”架构与交互式体验。它不仅提供单密钥加密，还支持整篇笔记加密，并具备全库扫描功能，可一键批量修复已泄露的明文密钥。此外，其剪贴板功能具有“自毁”特性，复制后自动设置易失性标志以绕过 Raycast 等剪贴板管理器，并在超时后自动清除，同时提供离线解密工具，确保无厂商锁定。

使用 KeyMask 前需注意，它依赖主口令进行密钥派生，若遗忘口令且未备份，加密数据将难以恢复。该插件不适合需要多人实时协作编辑同一笔记的场景，因为加密内容在协作端无法直接解密显示。此外，它主要解决存储安全问题，若你的需求仅是简单的密码生成或管理，而非在笔记中安全存储凭证，则可能显得功能过剩。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


