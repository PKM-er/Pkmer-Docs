---
uid: 1796981879489000
title: "Obsidian 插件：Pseudonymizer"
tags: ["安全与隐私", "数据处理", "文字处理", "obsidian插件"]
description: "将笔记中的个人数据替换为稳定的占位符，映射关系以加密形式存储在仓库中，阅读时则显示明文。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Pseudonymizer

> [!Note] 插件名片
> - 插件名称：Pseudonymizer
> - 插件作者：Johannes Kaindl
> - 插件说明：将笔记中的个人数据替换为稳定的占位符，映射关系以加密形式存储在仓库中，阅读时则显示明文。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['安全与隐私', '数据处理', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/johannes-kaindl/pseudonymizer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pseudonymizer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/johannes-kaindl/pseudonymizer/master/README.md)



## 概述

Pseudonymizer 旨在解决笔记同步、Git 提交或备份时个人数据泄露的风险。它通过伪名化技术，将笔记中的姓名、地址、电话等敏感信息替换为稳定的占位符，并将映射表加密存储在库中。这样，外部工具只能看到占位符和加密文件，而你在 Obsidian 阅读视图或实时预览中仍能看到明文，文件本身保持不变，实现了数据保护与阅读体验的平衡。

典型场景包括使用 Git 管理笔记库或开启 Obsidian Sync 时。例如，当你将包含客户联系方式的笔记推送到远程仓库，或同步到手机时，他人无法从文件内容中直接获取隐私信息。另一个场景是与其他插件协作，如邮件插件，可以在发送前自动将文本伪名化，发送后再还原，确保数据在传输过程中的安全性。

相比同类工具，Pseudonymizer 的特色在于其“稳定占位符”机制，确保同一人在不同笔记中拥有相同的标识，便于关联而不暴露身份。此外，它提供精细的审查窗口，让你决定每个新发现的值是替换、保留还是永久忽略，并支持合并或分离错误关联的数据。映射表按设备独立存储，避免同步冲突，且密钥保存在 Obsidian 安全存储中，不写入文件。

使用前需注意，这属于伪名化而非匿名化，不提供法律建议。若使用 Obsidian Sync，必须在所有设备上开启“同步其他类型文件”设置，否则加密映射表无法同步，导致其他设备无法解密。该插件不适合需要完全匿名化（即无法逆向还原）的场景，也不适合对同步配置不熟悉且不愿手动检查同步状态的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


