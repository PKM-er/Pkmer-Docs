---
uid: 1796981858588000
title: "Obsidian 插件：Just Simple Post Quantum Notes"
tags: ["安全与隐私", "编辑工具", "文字处理", "obsidian插件"]
description: "使用密码和后量子密钥封装技术，创建并编辑加密的 Markdown 笔记。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Just Simple Post Quantum Notes

> [!Note] 插件名片
> - 插件名称：Just Simple Post Quantum Notes
> - 插件作者：David Hurt
> - 插件说明：使用密码和后量子密钥封装技术，创建并编辑加密的 Markdown 笔记。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['安全与隐私', '编辑工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/davidhurtadoai/just-simple-post-quantum-notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?just-simple-post-quantum-cipher)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/davidhurtadoai/just-simple-post-quantum-notes/master/README.md)



## 概述

Just Simple Post Quantum Notes 允许你在 Obsidian 中创建并编辑加密的 Markdown 笔记。它采用后量子密钥封装技术，为每篇笔记提供独立的密码保护，确保数据在磁盘上以加密形式存储。该插件完全免费、开源且离线运行，无需注册账号或订阅服务，旨在帮助普通用户轻松管理少量敏感信息，如密码、备份代码或恢复说明，而无需复杂的配置过程。

典型使用场景包括记录高敏感度的个人凭证或紧急恢复指令。例如，你可以将银行登录密码或加密货币助记词存入加密笔记，平时保持锁定状态，仅在需要时输入密码解锁查看。由于每次解锁都需要重新输入密码，且支持自动锁定功能，它非常适合那些偶尔访问、但一旦泄露后果严重的机密信息，而非需要频繁编辑的日常笔记。

相比同类加密插件，该工具的核心特色在于对后量子密码学的支持，旨在应对未来量子计算可能带来的安全风险。它提供了直观的密码强度检测，并在解锁时执行高强度的 Argon2id 密钥推导，虽然这会导致解锁过程耗时较长（本地测试约 23 秒），但显著提升了离线暴力破解的难度。此外，插件在 Windows 和 macOS 上尝试启用窗口内容保护，防止屏幕截图工具捕获解锁后的内容，尽管外部物理拍摄无法被阻止。

使用前需注意，该插件目前处于早期预览阶段，尚未通过独立的安全审查，建议先用虚构数据充分测试。它不适合管理整个知识库或日常高频笔记，因为频繁的密码输入会降低效率。若存储重要机密，建议使用专门的 Vault 并仅安装此插件，以减少其他插件潜在的安全风险。同时，文件名、修改时间和文件大小在磁盘上依然可见，且解锁后的内容存在于内存中，需警惕系统休眠或崩溃转储可能带来的数据泄露风险。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


