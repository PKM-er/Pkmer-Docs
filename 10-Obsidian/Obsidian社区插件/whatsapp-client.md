---
uid: 1796981896121005
title: "Obsidian 插件：WhatsApp Client"
tags: ["第三方工具集成", "任务管理", "效率工具", "obsidian插件"]
description: "Obsidian 的 WhatsApp 客户端（基于 Evolution API），支持客户与订单工作流。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：WhatsApp Client

> [!Note] 插件名片
> - 插件名称：WhatsApp Client
> - 插件作者：cordelia242
> - 插件说明：Obsidian 的 WhatsApp 客户端（基于 Evolution API），支持客户与订单工作流。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '任务管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/cordelia242/obsidian-whatsapp-client)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?whatsapp-client)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/cordelia242/obsidian-whatsapp-client/master/README.md)



## 概述

WhatsApp Client 将 WhatsApp 聊天窗口直接嵌入 Obsidian，专为零售销售场景设计。它通过 Evolution API 连接 WhatsApp，让用户无需切换应用即可在笔记库中处理客户咨询。插件用自定义命令取代了传统的 Templater 模板，提供“新建客户”、“新建订单”等一键操作，确保销售流程在笔记库内闭环完成，同时支持桌面、手机和平板设备使用。

典型场景如：当客户在 WhatsApp 询问商品时，你可以直接在聊天侧边栏点击“新建订单”，系统会自动关联该客户并生成订单笔记；若客户尚未录入，可点击“创建客户”将联系人信息同步至笔记库。此外，发送支付二维码时，插件能自动将客户姓名填入说明文字，实现个性化收款通知，无需手动复制粘贴。

相比通用的 WhatsApp 集成插件，该插件深度结合了零售工作流。它具备智能识别机制，能处理 WhatsApp 的匿名 LID 标识，确保即使对方未显示手机号也能正确关联客户档案。特别值得注意的是，插件采用“按钮触发写入”机制，所有笔记均由用户主动点击创建，避免了多设备同步时自动写入导致的重复笔记问题，数据一致性更高。

使用前需自行部署 Evolution API 服务并配置服务器地址、实例及密钥，这增加了初始配置的技术门槛。若你的需求仅是个人聊天备份，或不需要将聊天记录转化为结构化的销售订单与客户档案，此插件可能过于复杂。此外，由于涉及 API 密钥存储，若使用同步功能，务必启用端到端加密以保障数据安全。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


