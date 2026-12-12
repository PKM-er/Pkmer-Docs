---
uid: 1796981880749000
title: "Obsidian 插件：Recipe Shopping List"
tags: ["第三方工具集成", "自动化与AI", "数据处理", "obsidian插件"]
description: "把食谱笔记里的食材一键同步到 Bring! 购物清单，支持基于 LLM 的单位统一和数量自动累加。- 本插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Recipe Shopping List

> [!Note] 插件名片
> - 插件名称：Recipe Shopping List
> - 插件作者：hretheum
> - 插件说明：把食谱笔记里的食材一键同步到 Bring! 购物清单，支持基于 LLM 的单位统一和数量自动累加。- 本插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '自动化与AI', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hretheum/recipe-shopping-list)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?recipe-shopping-list)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hretheum/recipe-shopping-list/master/README.md)



## 概述

Recipe Shopping List 插件旨在解决从食谱笔记到购物清单的繁琐手动转换问题。它通过调用大语言模型（LLM）对食材进行智能标准化，自动识别并合并不同食谱中的相同原料，同时统一计量单位。例如，将“2 汤匙切碎的莳萝”和“1 把莳萝”自动汇总为“2 把莳萝”，并标注来源食谱，最终一键同步至 Bring! 购物应用，极大简化了备餐前的采购准备流程。

典型使用场景包括：当你计划周末制作多道菜肴时，只需选中相关的食谱笔记，插件会自动提取食材并计算总量；或者在调整份量时，利用份量乘数功能快速缩放所有食材数量，无需手动重新计算。例如，将原本供 4 人食用的食谱调整为 2 人份，插件会自动将“500 克面粉”调整为“250 克面粉”，确保购物清单准确无误。

相比其他插件，其核心特色在于基于 LLM 的语义理解能力，能处理复杂的单位换算和自然语言描述，而非简单的文本匹配。它支持本地运行模型（如 Ollama），确保食谱数据隐私不离开本地设备。此外，插件提供发送前的审核界面，允许用户手动修正名称或剔除已有食材，并通过在笔记元数据中标记“已发送”状态，避免重复添加，体现了对数据准确性和用户控制权的重视。

使用前需注意，该插件依赖 Bring! 的非官方 Web API，存在因 Bring! 服务更新而失效的风险，且需自备 Bring! 账号及支持 OpenAI 接口的 LLM 服务。它不适合那些完全离线、无法访问 Bring! 云端服务，或不希望依赖第三方购物应用的用户。若你偏好完全本地化的购物清单管理，或担心非官方 API 的稳定性，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


