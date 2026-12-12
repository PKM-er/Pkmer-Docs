---
uid: 1796981848471000
title: "Obsidian 插件：CryptMark"
tags: ["安全与隐私", "编辑工具", "文件管理", "obsidian插件"]
description: "用原生 Markdown 编辑创建加密私密笔记，支持行内输入密码和自动锁定。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：CryptMark

> [!Note] 插件名片
> - 插件名称：CryptMark
> - 插件作者：Drongo
> - 插件说明：用原生 Markdown 编辑创建加密私密笔记，支持行内输入密码和自动锁定。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['安全与隐私', '编辑工具', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/littledrongo/CryptMark)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cryptmark)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/littledrongo/CryptMark/master/README.md)



## 概述

CryptMark 允许你在 Obsidian 中创建独立的加密笔记，这些文件以 `.secret` 格式存储，并在文件资源管理器中显示专属徽章。解锁后，你可以直接使用 Obsidian 原生的 Markdown 编辑器进行写作，支持源码视图、阅读视图以及自动保存功能。这种设计让你无需切换工具或学习新界面，就能在熟悉的编辑环境中处理敏感内容，同时通过内嵌在笔记中的密码表单完成身份验证，操作流畅且直观。

典型的使用场景包括记录个人密码、银行账号或私密日记。例如，当你需要快速查阅某个网站的登录凭证时，只需打开对应的 `.secret` 文件，在页面顶部输入密码即可解锁并查看明文内容；编辑完成后，点击“关闭并锁定”按钮，笔记会立即恢复为加密状态。此外，如果你习惯使用 Git 进行笔记同步，该插件确保磁盘上只存在密文，避免了敏感信息在版本控制中泄露的风险，适合对数据隐私有较高要求的用户。

相比其他加密插件，CryptMark 的核心优势在于其与 Obsidian 原生编辑体验的无缝集成，以及灵活的自动锁定机制。它默认在全局空闲 1 分钟后自动锁定，也可配置为切换标签页或窗口失去焦点时立即锁定，有效防止他人窥屏。此外，插件支持修改密码，旧密码随即失效，并采用比较并交换（compare-and-swap）机制写入文件，确保在同步或 Git 操作中的数据安全。界面支持中文，降低了语言门槛。

使用前需注意，CryptMark 仅识别其生成的 `.secret` 格式，拒绝打开或覆盖其他来源的同名文件，因此不适合用于解密第三方加密笔记。最重要的是，一旦忘记密码，数据将无法恢复，请务必牢记密码或设置提示。该插件更适合需要本地加密存储且依赖 Obsidian 工作流的个人用户，而非需要复杂权限管理或团队协作的企业级场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


