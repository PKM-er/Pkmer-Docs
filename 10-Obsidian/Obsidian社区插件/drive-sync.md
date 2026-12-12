---
uid: 1796981850961000
title: "Obsidian 插件：Drive Sync"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "一条命令，就能把你的仓库同步到 Google Drive 的指定文件夹。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Drive Sync

> [!Note] 插件名片
> - 插件名称：Drive Sync
> - 插件作者：daniel
> - 插件说明：一条命令，就能把你的仓库同步到 Google Drive 的指定文件夹。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/danzne/obsidian-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?drive-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/danzne/obsidian-sync/master/README.md)



## 概述

Drive Sync 允许通过单条命令将 Obsidian 库与 Google Drive 中的指定文件夹进行同步，支持桌面端和移动端。笔记以纯文本形式存储在 `My Drive/obsidian/<库名>/` 目录下。同步操作完全由用户手动触发，可通过命令面板或侧边栏图标执行，确保数据仅在需要时传输，避免后台自动同步带来的不可控风险。

典型场景包括多设备间的工作流衔接：例如在办公室电脑完成笔记编辑后，点击同步即可将最新内容上传至云端；回家使用手机或平板时，再次执行同步命令即可获取更新。若两台设备同时修改了同一篇笔记，插件会保留两个版本，本地版本为主文件，另一版本以带时间戳的冲突文件名保存在旁，方便后续手动合并。

相比依赖第三方服务或复杂配置的同类插件，Drive Sync 直接对接 Google Drive API，不收集任何遥测数据，且密钥与刷新令牌存储在 Obsidian 的安全存储中，不会随笔记同步或记录日志。其冲突处理机制简单透明，始终保留双方版本，避免数据丢失，适合重视数据自主权的用户。

需注意，该插件目前处于 1.0.0 版本，虽经自动化测试，但真实环境验证仍在进行中，首次使用前务必备份库文件。此外，它不支持同步删除或重命名操作，旧文件会残留在其他设备；空文件夹也不会被同步。若你依赖自动实时同步、需要处理大量超过 100MB 的文件，或希望自动解决冲突，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


