---
uid: 1796981848997000
title: "Obsidian 插件：Data Architecture Mapper"
tags: ["图表与可视化", "数据处理", "第三方工具集成", "数据分析", "obsidian插件"]
description: "从仓库配置文件入手，发现、可视化、验证并记录 Kafka Connect 及数据平台架构。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Data Architecture Mapper

> [!Note] 插件名片
> - 插件名称：Data Architecture Mapper
> - 插件作者：Alexandre Charbit
> - 插件说明：从仓库配置文件入手，发现、可视化、验证并记录 Kafka Connect 及数据平台架构。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '数据处理', '第三方工具集成', '数据分析', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/alex3l3t33/data-architecture-mapper)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?data-architecture-mapper)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/alex3l3t33/data-architecture-mapper/master/README.md)



## 概述

Data Architecture Mapper 是一款本地优先的 Obsidian 插件，旨在解决数据平台架构可视化与文档化的难题。它通过扫描 Vault 中的配置文件，自动发现 Kafka Connect 连接器及相关基础设施，生成包含组件清单、数据流图、验证结果和交互式仪表板的完整架构视图。该插件不依赖外部服务器，所有静态发现过程均在本地完成，确保配置数据的安全性与隐私，同时提供基于证据的组件库存和确定性的 Markdown 文档输出。

典型使用场景包括梳理复杂的数据管道依赖关系和对比不同环境的配置差异。例如，当团队需要排查生产环境中的数据延迟问题时，可以利用插件生成的交互式图谱快速定位上游依赖和潜在瓶颈；或者在开发、预发布和生产环境之间进行迁移时，通过环境对比功能直观查看配置项的变更，确保部署一致性。此外，插件支持递归发现和增量刷新，能自动适应 Vault 中文件的创建、修改或删除，保持架构视图的实时性。

相比同类工具，其特色在于对多种数据源和基础设施的深度支持，包括 MongoDB、JDBC、Debezium 等专用语义解析，以及 Kubernetes、Docker Compose 和 Strimzi 资源的识别。插件具备强大的血缘分析能力，支持扇入扇出、循环依赖检测及爆炸半径分析，帮助用户理解数据流动的全貌。同时，它内置了敏感信息脱敏机制，自动遮蔽凭证密钥和认证 URL，确保生成的文档和图表不包含敏感数据，适合在团队内安全共享。

使用前需注意，虽然核心扫描是本地行为，但“运行脚本”功能会启动本地 Bash 文件，拥有当前桌面账户的网络和文件访问权限，需谨慎配置。该插件主要面向 Kafka Connect 生态，若你的数据平台不涉及 Kafka 或相关连接器，其价值将大打折扣。此外，插件不维护连接器厂商的允许列表，未知类会被视为通用连接器，因此对于高度定制化的内部连接器，可能需要手动补充架构描述符以完善边界定义。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


