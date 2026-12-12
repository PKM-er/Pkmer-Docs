---
uid: 1796981894410000
title: "Obsidian 插件：Vault Screen Lock"
tags: ["安全与隐私", "效率工具", "obsidian插件"]
description: "当应用失去焦点时，用密码锁定仓库工作区。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Screen Lock

> [!Note] 插件名片
> - 插件名称：Vault Screen Lock
> - 插件作者：Zhiyuan Ju
> - 插件说明：当应用失去焦点时，用密码锁定仓库工作区。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['安全与隐私', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/juzhiyuan/obsidian-vault-screen-lock)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-screen-lock)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/juzhiyuan/obsidian-vault-screen-lock/master/README.md)



## 概述

Vault Screen Lock 为 Obsidian 工作区提供基于本地密码的锁定机制。当应用失去焦点或触发系统锁屏信号时，插件会立即锁定主窗口及所有弹出窗口，防止他人随意浏览笔记。重新打开库或返回被锁定的工作区时，必须输入正确密码才能继续操作，从而在物理访问层面增加一道隐私屏障。

该插件适用于需要保护敏感笔记内容的日常场景。例如，在公共电脑或共享设备上使用 Obsidian 时，若临时离开座位，系统锁屏信号会自动触发插件锁定界面，避免旁人窥视。在移动设备上，你可以设置后台宽限期，当应用退至后台超过设定时间（如 15 秒）后自动锁定，确保手机被他人拿起时无法直接查看笔记内容。

相比其他类似工具，Vault Screen Lock 完全离线运行，不依赖云端服务，密码验证器仅存储在本地设备中，保护了数据隐私。它支持桌面端系统锁屏信号检测与移动端后台生命周期管理，且无需额外配置即可在大多数现代操作系统上工作。此外，插件允许通过命令面板手动触发锁定，提供了灵活的控制选项，适合对隐私有较高要求的用户。

需要注意的是，该插件仅作为防止 casual access 的隐私屏幕，笔记和附件在磁盘上仍保持明文可读，无法抵御拥有文件系统访问权限的攻击者。如果忘记密码，需通过开发者工具重置验证器，过程较为繁琐。此外，桌面端的锁屏检测依赖操作系统信号，部分环境可能需手动启用检测功能。如果你需要企业级的数据加密或防黑客破解能力，此插件并不适合，它主要解决的是物理接触层面的临时隐私保护需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


