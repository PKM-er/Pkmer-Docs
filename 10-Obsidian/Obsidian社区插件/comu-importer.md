---
uid: 1796981847921003
title: "Obsidian 插件：Comu Importer"
tags: ["第三方工具集成", "效率工具", "文字处理", "obsidian插件"]
description: "将 Comu 的录音、文字记录、摘要和待办事项导入笔记。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Comu Importer

> [!Note] 插件名片
> - 插件名称：Comu Importer
> - 插件作者：Charles Kelsoe
> - 插件说明：将 Comu 的录音、文字记录、摘要和待办事项导入笔记。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '效率工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ckelsoe/obsidian-comu-importer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?comu-importer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ckelsoe/obsidian-comu-importer/master/README.md)



## 概述

Comu Importer 旨在将 Comu 平台上的录音内容无缝迁移至 Obsidian 笔记库。它利用 Comu 官方 API，将每条录音转化为结构化的笔记，自动整合 AI 生成的摘要、核心洞察、行动项、章节列表及包含说话人和时间戳的完整转录文本。用户还可选择将原始音频文件下载并嵌入笔记中，实现从录音到知识管理的完整闭环。

典型场景适用于会议记录或访谈整理。例如，在参加完一场产品评审会后，你可以一键导入该录音，插件会自动提取其中的待办事项并转化为 Obsidian 任务列表，同时保留完整的对话转录供后续查阅。若你经常进行播客录制，该插件能帮你快速归档每期节目的文字稿和音频，无需手动复制粘贴，极大提升了资料整理的效率。

相比其他仅支持文本导入的工具，Comu Importer 的特色在于其“只读”安全机制与智能同步能力。它严格遵循 Comu API 的只读限制，绝不会修改或删除你在 Comu 账号中的任何数据。此外，插件具备后台自动同步功能，能识别录音内容的真实变更（而非仅仅查看记录），并在笔记中保留用户手动添加的额外文字，确保个性化内容不被覆盖。

使用前需注意，该插件仅支持 Comu 的 Premium 或 Elite 会员，Starter 计划无法使用。由于 Comu API 每日有 1000 次请求限制，且无法区分“查看”与“修改”，插件通过内部逻辑规避了部分误判，但高频用户可能需留意 API 额度。如果你不需要将录音转化为结构化笔记，或仅希望备份原始音频而不关心文本内容，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


