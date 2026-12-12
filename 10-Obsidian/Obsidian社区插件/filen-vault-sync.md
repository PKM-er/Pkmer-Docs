---
uid: 1796981852281010
title: "Obsidian 插件：Filen Vault Sync"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "安全与隐私", "obsidian插件"]
description: "让你的仓库和 Filen 实现双向同步。Filen 是一款零知识、端到端加密的云存储服务。支持桌面端和移动端。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Filen Vault Sync

> [!Note] 插件名片
> - 插件名称：Filen Vault Sync
> - 插件作者：grizzzlyy
> - 插件说明：让你的仓库和 Filen 实现双向同步。Filen 是一款零知识、端到端加密的云存储服务。支持桌面端和移动端。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/grizzzlyy/obsidian-filen-cloud-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?filen-vault-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/grizzzlyy/obsidian-filen-cloud-sync/master/README.md)



## 概述

Filen Vault Sync 实现了 Obsidian 库与 Filen 云存储之间的双向同步，核心在于零知识端到端加密。所有数据在离开设备前即完成本地加密，密码仅用于一次性推导密钥，绝不存储或上传。该插件支持桌面与移动端，无需代理服务器或额外依赖，确保你的笔记内容、文件名及大小对云服务商完全不可见，在保障隐私的同时实现多设备数据一致。

典型场景包括通勤路上用手机修改笔记，回家后电脑自动同步最新内容；或在多台设备间共享配置，通过选择性同步功能将外观、快捷键等设置从一台设备推送到另一台。例如，你可以忽略大型附件文件夹，仅同步文本笔记和插件列表，既节省流量又保持环境一致。此外，当网络断开时，插件会静默暂停同步并在状态栏显示离线，恢复网络后自动续传，无需手动干预。

相比同类工具，其特色在于完善的冲突处理与安全防护。默认保留冲突双方的副本，并提供侧边栏合并视图供用户手动决定；所有删除操作均进入可恢复的回收站，杜绝误删风险。插件还内置干运行预览功能，允许你在执行同步前查看具体的上传、下载及字节数计划，避免意外覆盖。此外，它支持版本历史浏览与恢复，以及通过粘贴设置链接快速在新设备上完成初始化，无需重复输入敏感信息。

使用前需注意，同一库中不可同时运行 Obsidian Sync、Syncthing 或 iCloud 等其他同步工具，否则会导致文件冲突。同步仅在 Obsidian 运行时触发，移动端后台挂起期间不会同步。默认跳过超过 50 MB 的文件，如需同步大文件需调整设置。若初始同步时两端均已有文件，同名差异文件会生成冲突副本，建议首次使用保持一端为空以确保干净种子状态。不适合需要实时毫秒级同步或依赖云端在线编辑协作的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


