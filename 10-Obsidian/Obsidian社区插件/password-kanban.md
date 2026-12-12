---
uid: 1796981876824001
title: "Obsidian 插件：Password Kanban"
tags: ["安全与隐私", "任务管理", "效率工具", "obsidian插件"]
description: "一款基于分类的加密密码板插件，专为 Obsidian 打造。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Password Kanban

> [!Note] 插件名片
> - 插件名称：Password Kanban
> - 插件作者：Yurden
> - 插件说明：一款基于分类的加密密码板插件，专为 Obsidian 打造。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['安全与隐私', '任务管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yurden-mskv/obsidian-password-kanban)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?password-kanban)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yurden-mskv/obsidian-password-kanban/master/README.md)



## 概述

Password Kanban 将加密的密码管理功能以看板形式集成进 Obsidian，解决传统密码管理器界面割裂的问题。它允许用户通过拖拽卡片和列来分类整理凭证，支持自定义字段、搜索及一键复制。所有数据以 AES-256-GCM 标准加密存储，不写入 Markdown 笔记，确保隐私安全。

典型场景包括集中管理各类账号凭证或整理数字资产。例如，你可以创建“工作”和“个人”两列，将银行、邮箱等卡片拖入对应栏目；在编辑卡片时，若字段名包含“password”，系统会自动掩码显示，点击即可临时查看或一键复制。这种可视化布局比列表式管理更直观，便于快速定位特定类别的凭证。

相比普通笔记记录，该插件提供强制加密与自动锁定机制。当 Obsidian 失去焦点或闲置五分钟后，库会自动锁定，需输入主密码才能解锁。此外，它具备智能识别能力，自动检测含“password”或“пароль”的字段进行保护，并内置密码生成器。界面完全跟随 Obsidian 主题，支持中英文自动切换，无需额外配置即可融入现有工作流。

使用前需注意，主密码一旦遗忘无法找回，且当前版本不支持导出、自动备份或修改主密码功能。它不适合需要频繁跨设备同步且无法确保同步完成的场景，因为同步冲突需手动恢复。此外，插件未通过独立安全审计，仅保护静态数据，无法防御设备解锁后的恶意软件。若你依赖自动备份或需要复杂的权限管理，此插件可能无法满足需求，建议配合独立的 vault 备份策略使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


