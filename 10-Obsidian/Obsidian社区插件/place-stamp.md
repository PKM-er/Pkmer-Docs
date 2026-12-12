---
uid: 1796981877558001
title: "Obsidian 插件：Place Stamp"
tags: ["地图与位置", "编辑工具", "效率工具", "obsidian插件"]
description: "在笔记中添加你当前的位置名称 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Place Stamp

> [!Note] 插件名片
> - 插件名称：Place Stamp
> - 插件作者：nimar
> - 插件说明：在笔记中添加你当前的位置名称 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['地图与位置', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nimarb/place-stamp-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?place-stamp)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nimarb/place-stamp-obsidian/master/README.md)



## 概述

Place Stamp 旨在解决笔记中地理位置信息缺失或格式不统一的问题，核心功能是将当前所在位置自动转化为城市或国家名称，并填入笔记模板。它通过读取笔记坐标、设备覆盖设置、桌面端映射规则或 IP 估算来确定位置，利用内置的 GeoNames 数据库将坐标转换为具体的地名。随后，插件会识别并替换笔记中的特定占位符，如 `{{place-stamp:city}}`，将其转换为实际的城市名或带有自定义路径的链接，从而快速生成结构化的位置记录。

典型场景包括在每日笔记中自动记录当天所在城市，或整理旅行日志时批量填充地点标签。例如，若将链接路径设置为 `location/{{name}}`，在慕尼黑时，插件会将 `[[{{place-stamp:city-full}}]]` 替换为 `[[location/Munich]]`，直接生成指向本地文件夹的链接。对于经常在不同网络环境工作的用户，可以通过设置映射规则，将特定的显示器序列号或 DNS 后缀关联到固定城市，实现“回家即自动标记为柏林”的效果。

相比其他仅依赖 IP 定位的插件，Place Stamp 的特色在于其灵活的本地映射机制和离线能力。它支持通过显示器序列号或 DNS 后缀精确匹配城市，避免了 IP 定位在动态网络下的误差。此外，它内置了经过压缩优化的 GeoNames 数据库，无需联网即可将坐标转换为地名，保护了用户隐私。插件还允许用户手动校正位置或设置临时覆盖，确保在定位不准时能迅速修正，适合对数据准确性有较高要求的知识管理需求。

使用前需注意，桌面端的映射规则依赖本地环境检测，Linux 系统需配置 NetworkManager 和 X11，移动端则主要依赖笔记坐标或 IP 估算，精度可能受限。该插件不适合需要实时高精度 GPS 轨迹记录的场景，因为它主要处理静态的位置名称而非连续坐标。若你的笔记管理不涉及地理位置标签，或主要使用移动端且无法提供准确坐标，此插件可能无法发挥最大效用。建议先在设置中测试映射规则，确保链接路径符合个人库结构。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


