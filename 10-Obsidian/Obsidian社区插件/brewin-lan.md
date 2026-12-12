---
uid: 1796981846044006
title: "Obsidian 插件：Brewin LAN"
tags: ["图表与可视化", "数据处理", "效率工具", "obsidian插件"]
description: "把你的家庭网络画成笔记：带类型图标的设备、IP 和 VLAN 规划、交换机端口、实时拓扑图、PoE 和电源预算、地址检查，以及 dnsmasq 和 hosts 导出。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Brewin LAN

> [!Note] 插件名片
> - 插件名称：Brewin LAN
> - 插件作者：Salvador Dali
> - 插件说明：把你的家庭网络画成笔记：带类型图标的设备、IP 和 VLAN 规划、交换机端口、实时拓扑图、PoE 和电源预算、地址检查，以及 dnsmasq 和 hosts 导出。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lepusgriseo/brewin-lan)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?brewin-lan)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lepusgriseo/brewin-lan/master/README.md)



## 概述

Brewin LAN 将家庭网络转化为 Obsidian 笔记，通过读取设备、VLAN 及子网的元数据，自动生成拓扑图、检查地址分配、映射交换机端口，并导出 DHCP、DNS 和 hosts 配置。它不存储额外数据，所有笔记在插件关闭时依然独立可用，确保数据主权完全掌握在用户手中。

想象一下，当你需要排查网络故障或规划新设备时，只需查看自动生成的拓扑图，即可直观看到从互联网到路由器的连接路径。例如，若发现某台设备插错了端口，插件会立即标记出“光口接电口”或“速度不匹配”等错误，甚至能追踪数据包在不同 VLAN 间的跳转路径，让复杂的网络结构一目了然。

相比同类插件，其特色在于深度的硬件级校验与自动化修复。它不仅记录逻辑配置，还详细管理物理端口类型（如 RJ45或 SFP+），能识别出因线缆不兼容导致的潜在故障。此外，它提供了一键式修复建议，比如自动预留冲突的 IP 地址或调整子网掩码，将繁琐的 YAML 编辑简化为点击操作，极大降低了维护门槛。

需要注意的是，该插件高度依赖笔记中 Frontmatter 元数据的准确性，若手动编辑混乱，健康检查可能会产生大量误报。它更适合追求结构化、自动化管理的极客用户，不适合仅需要简单 IP 列表记录或完全不想维护笔记格式的用户。对于网络结构极其复杂且缺乏规范命名习惯的场景，初期整理成本较高。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


