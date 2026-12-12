---
uid: 1796981854003000
title: "Obsidian 插件：Graphiti Bridge"
tags: ["图谱", "第三方工具集成", "数据处理", "obsidian插件"]
description: "探索时间知识图谱，并将你的仓库连接到本地的 Graphiti 服务。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Graphiti Bridge

> [!Note] 插件名片
> - 插件名称：Graphiti Bridge
> - 插件作者：Rander Carrijo
> - 插件说明：探索时间知识图谱，并将你的仓库连接到本地的 Graphiti 服务。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图谱', '第三方工具集成', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/randercarrijo/graphiti-bridge)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?graphiti-bridge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/randercarrijo/graphiti-bridge/master/README.md)



## 概述

Graphiti Bridge 旨在将 Obsidian 与本地运行的 Graphiti 知识图谱服务连接，提供两种核心检索模式。你可以直接在当前库中搜索所有 Markdown 笔记，该功能完全离线运行，不依赖外部服务，且不会上传任何数据；或者，通过配置本地 Python 伴侣进程，你可以以只读方式查询已存在于 Graphiti 中的结构化事实。插件本身不安装服务器，也不负责将笔记转化为图谱数据，它仅作为一个访问接口，要求你的 Graphiti 部署已具备数据摄入和投影能力。

典型场景包括快速定位库内未索引的笔记，以及跨项目检索特定知识事实。例如，当你需要查找某个分散在不同项目中的概念时，全库搜索能忽略大小写和重音符号，快速列出最多 30 个匹配结果及路径。若你已建立知识图谱，想验证某条事实是否已被正确摄入，可通过“按项目搜索 Graphiti 事实”功能，选择授权组并查询已知事实，确认其状态和可见性，从而验证图谱数据的完整性。

相比通用搜索插件，Graphiti Bridge 的特色在于其严格的安全边界和只读特性。全库搜索完全在本地进行，绝不将查询或笔记内容发送至 Graphiti，保护隐私。事实搜索则通过本地回环地址通信，需配置独立的 Bridge 令牌进行授权，该令牌与 AI 提供商密钥严格分离。插件不编辑笔记、不注册决策，也不替代现有的代理工作流，确保你现有的摄入和投影服务不受干扰，仅作为额外的只读查询入口存在。

使用前需注意，该插件仅支持 Obsidian 桌面版，不支持移动端，且要求本地运行兼容的 Graphiti MCP 服务器和 Python 伴侣进程。它不负责安装或更新这些依赖服务，也不支持远程主机名或 stdio 传输，仅接受本地回环连接。若你的需求是自动将笔记转化为图谱数据、管理服务器生命周期或进行写入操作，此插件并不适合，因为它是一个纯粹的只读界面，所有数据变更需由现有的 Graphiti 部署负责。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


