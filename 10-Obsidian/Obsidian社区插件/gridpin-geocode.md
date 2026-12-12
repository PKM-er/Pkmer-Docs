---
uid: 1796981854026000
title: "Obsidian 插件：GridPin geocode"
tags: ["地图与位置", "数据处理", "第三方工具集成", "obsidian插件"]
description: "将笔记中的地址属性地理编码为地图视图所需的坐标，支持使用您自建的本地 GridPin 服务器。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GridPin geocode

> [!Note] 插件名片
> - 插件名称：GridPin geocode
> - 插件作者：GridPin
> - 插件说明：将笔记中的地址属性地理编码为地图视图所需的坐标，支持使用您自建的本地 GridPin 服务器。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['地图与位置', '数据处理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gridpin/obsidian-gridpin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gridpin-geocode)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gridpin/obsidian-gridpin/master/README.md)



## 概述

GridPin geocode 旨在解决笔记地址无法自动转化为地图坐标的问题。它读取笔记中的 `address` 属性，通过调用你本地部署的 GridPin 服务器，将地址解析为经纬度并写入 `location` 属性。这一过程完全在私有网络或本机完成，不依赖任何外部云服务，无需注册账号，也没有遥测数据，确保你的地理数据隐私安全。

典型场景适用于需要精确地理定位的笔记管理。例如，你记录了一条巴黎的地址，运行插件后，笔记属性中会自动填入对应的经纬度坐标，并显示匹配精度（如 PointAddress）。若服务器返回的匹配结果较弱（如仅匹配到城市级别），插件会保留笔记原状并展示最佳猜测，避免错误数据覆盖。

相比其他依赖在线 API 的地理编码插件，其核心特色在于数据主权与离线能力。所有计算由你控制的 GridPin 服务器完成，支持澳大利亚、法国、德国、美国等 15 个国家的数据文件。插件会根据服务器反馈智能处理：确切匹配时写入坐标，无匹配或服务器异常时则保持笔记不变并提示原因，避免了因网络波动或数据缺失导致的笔记污染。

使用前必须自行部署 GridPin 服务器，支持直接运行或 Docker 容器方式。目前仅支持桌面端使用，移动端因网络限制无法连接本地服务器。此外，该插件仅支持上述 15 个国家的数据，若你的笔记地址涉及其他国家，或你希望完全自动化、无需维护本地服务的体验，此插件可能不适合你。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


