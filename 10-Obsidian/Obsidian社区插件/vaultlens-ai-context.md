---
uid: 1796981894913000
title: "Obsidian 插件：VaultLens Context Shield"
tags: ["安全与隐私", "数据分析", "效率工具", "obsidian插件"]
description: "测量笔记和 wikilink 的 token 消耗，将关联的 Markdown 上下文打包，并在本地自动脱敏个人敏感信息（PII），离线审计仓库健康状况——此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：VaultLens Context Shield

> [!Note] 插件名片
> - 插件名称：VaultLens Context Shield
> - 插件作者：peco
> - 插件说明：测量笔记和 wikilink 的 token 消耗，将关联的 Markdown 上下文打包，并在本地自动脱敏个人敏感信息（PII），离线审计仓库健康状况——此插件未经 Obsidian 官方人工审核。
> - 插件分类：['安全与隐私', '数据分析', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/pecopeko/obsidian-vaultlens)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vaultlens-ai-context)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/pecopeko/obsidian-vaultlens/master/README.md)



## 概述

VaultLens Context Shield 是一款专为隐私敏感用户设计的本地化 AI 上下文管理工具。它解决了将笔记粘贴到 ChatGPT 或 Claude 等外部 AI 时泄露敏感信息的痛点，核心功能包括实时显示当前笔记及关联链接的 Token 消耗，以及在复制前自动识别并遮蔽邮件、API 密钥、日本个人编号等隐私数据，确保数据在离开本地前已完成脱敏处理。

典型场景如咨询客户项目时，你希望让 AI 理解上下文但不想暴露客户名称。插件可将当前笔记及一跳或两跳内的 wikilink 内容打包，自动将“Acme Holdings”替换为占位符 `[[ALIAS_1]]`，并将 AWS 密钥替换为 `[[SECRET_AWS_1]]`。复制给 AI 后，当 AI 回复中包含这些占位符时，你可以一键将回复中的占位符还原为原始值，既利用了 AI 能力又保护了机密。

相比同类插件，其最大特色是“可逆遮蔽”与“离线审计”。它不仅遮蔽数据，还允许在本地内存中安全还原，且全程零网络请求，无云端遥测。此外，它支持多语言 Token 精确计算，覆盖日语、中文及代码，并能生成包含断链审计和 Token 热力图的离线健康报告，帮助用户在不联网的情况下掌握知识库的“成本”结构。

需要注意的是，该插件的 Pro 功能（如全库审计和批量导出 JSONL）需通过离线 ES256 许可证解锁，非完全免费。它主要服务于需要频繁与外部 AI 交互且对数据隐私有极高要求的用户。如果你的工作流不涉及敏感数据，或不需要复杂的 Token 成本监控，基础功能可能略显冗余，此时仅使用其状态栏监控或许已足够。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


