---
uid: 1796981886542000
title: "Obsidian 插件：Strata Mind"
tags: ["思维导图", "自动化与AI", "第三方工具集成", "安全与隐私", "obsidian插件"]
description: "借助 Ollama 本地 AI 模型，把任意笔记变成可编辑的思维导图。全程私密离线，与笔记实时同步，还能识别 Strata Links 中的人物、项目和账户。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Strata Mind

> [!Note] 插件名片
> - 插件名称：Strata Mind
> - 插件作者：sene-kela
> - 插件说明：借助 Ollama 本地 AI 模型，把任意笔记变成可编辑的思维导图。全程私密离线，与笔记实时同步，还能识别 Strata Links 中的人物、项目和账户。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['思维导图', '自动化与AI', '第三方工具集成', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/senekela/strata-mind)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?strata-mind)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/senekela/strata-mind/master/README.md)



## 概述

Strata Mind 将笔记转化为可编辑的思维导图，核心在于利用本地运行的 AI 模型进行内容解析。它通过 Ollama 在用户设备上执行推理，确保数据隐私与离线可用性。生成的导图以独立文件形式保存，并与原笔记保持同步，支持对节点位置、标签及连接线的自由调整，实现从文本到可视化结构的无缝转换。

典型场景包括快速梳理复杂文档或会议记录。例如，阅读一篇长技术文章后，点击图标即可生成结构清晰的导图，帮助快速把握核心观点；在整理项目笔记时，若安装了 Strata Links 插件，人物、项目等实体将自动识别并显示为带有头像的专属节点，便于追踪相关关系与上下文。

相比依赖云端服务的同类插件，Strata Mind 的最大特色是完全本地化运行，无网络延迟且保护数据隐私。它具备实时生成能力，节点随模型输出逐步出现，用户可随时中断。此外，插件支持版本历史回溯，每次重新生成前自动保存状态，允许预览或恢复旧版本，确保编辑过程的安全性与灵活性。

使用前需确保已安装并运行 Ollama，且电脑性能足以支撑所选模型。该插件不适合需要频繁跨设备同步导图或依赖云端协作的场景，因为导图文件存储在本地。若笔记内容极度复杂或节点数量庞大，可能需要调整最大节点数设置或选用更大参数量级的模型，否则可能导致导图结构过于简略或生成速度过慢。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


