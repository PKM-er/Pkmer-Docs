---
uid: 1796981891957000
title: "Obsidian 插件：Typecho Smart Publisher"
tags: ["发布工具", "第三方工具集成", "自动化与AI", "安全与隐私", "obsidian插件"]
description: "通过 XML-RPC 将笔记发布到 Typecho，支持本地自动分类、敏感信息扫描、页面覆盖保护以及图片自动上传。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Typecho Smart Publisher

> [!Note] 插件名片
> - 插件名称：Typecho Smart Publisher
> - 插件作者：INTO
> - 插件说明：通过 XML-RPC 将笔记发布到 Typecho，支持本地自动分类、敏感信息扫描、页面覆盖保护以及图片自动上传。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['发布工具', '第三方工具集成', '自动化与AI', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lntomf/typecho-smart-publisher)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?typecho-smart-publisher)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lntomf/typecho-smart-publisher/master/README.md)



## 概述

Typecho Smart Publisher 专为将 Obsidian 笔记一键发布到 Typecho 博客而设计，核心在于通过 XML-RPC 协议实现自动化发布流程。它内置了本地确定性自动分类引擎，能根据笔记的文件夹路径、标题及关键词权重，精准匹配你博客后台现有的分类列表，确保文章不会因分类错误而被静默丢弃。此外，插件还具备自动上传本地图片并回写元数据的功能，让发布过程既高效又整洁。

典型的使用场景包括日常技术博客的更新与维护。例如，当你写完一篇包含本地截图的技术教程时，插件会自动识别并上传图片，同时扫描内容中是否意外包含了 API 密钥或内网 IP 等敏感信息，防止隐私泄露。另一个场景是更新博客的“关于我”页面，插件会检测远程页面状态，若发现目标 ID 对应的是静态页面而非文章，会阻止误操作覆盖，除非你明确选择新建文章，从而保护了博客结构的安全。

相比其他发布插件，该工具最大的特色在于“零外部依赖”与“隐私守护”。它完全基于 TypeScript 实现，无需启动 Python 服务或终端窗口，在 Windows、macOS、Linux 以及 iOS、Android 移动端均能无缝运行。其独有的预检弹窗会在发布前汇总检查标题、空正文、未闭合代码块及分类合规性，让你在一次确认中完成所有校验，避免了发布后才发现格式错乱的尴尬。

使用前需注意，该插件要求你的 Typecho 后台已开启 XML-RPC 接口，且分类名称需与插件规则严格匹配。它不适合需要复杂 AI 辅助写作或依赖云端大模型进行内容生成的用户，因为其分类逻辑完全基于本地规则。此外，如果你频繁修改博客后台的分类结构，需同步更新插件中的分类白名单，否则可能导致发布失败或分类错误。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


