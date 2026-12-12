---
uid: 1796981894893000
title: "Obsidian 插件：VaultDAV"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "通过 WebDAV 与 Nextcloud 实现仓库的双向同步。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：VaultDAV

> [!Note] 插件名片
> - 插件名称：VaultDAV
> - 插件作者：Stefan Stark
> - 插件说明：通过 WebDAV 与 Nextcloud 实现仓库的双向同步。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/akjir/vaultdav)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vaultdav)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/akjir/vaultdav/master/README.md)



## 概述

VaultDAV 专为 Obsidian 用户打造，实现笔记库与 Nextcloud 服务器之间的双向实时同步。它通过 WebDAV 协议，将本地笔记、附件及常规文件夹与云端数据保持一致，支持桌面端、Android 及 iOS 平台。插件会自动追踪文件修改时间与 ETag，确保新增、编辑和删除操作能准确同步，无需手动干预，让多设备间的笔记内容始终保持最新状态。

典型场景包括在办公室电脑完成笔记后，回家用手机或平板继续编辑，插件会在后台自动同步变更。例如，你在 iOS 设备上修改了某篇笔记，下次在桌面端打开 Obsidian 时，插件会立即拉取最新内容；若你在云端删除了某个附件，本地也会同步移除。这种无缝衔接特别适合需要在不同设备间频繁切换工作环境的用户。

相比其他同步方案，VaultDAV 提供了灵活的冲突处理策略，默认保留双方版本并创建冲突副本，也可设置为“最新优先”。它支持大文件分块上传与并行下载，提升传输效率，且零运行时依赖，不发送任何遥测数据，仅与配置的 Nextcloud 服务器通信，隐私安全性高。同步日志可导出为 Markdown，便于排查问题。

需注意，iOS 设备不支持自签名 TLS 证书，必须使用 Let's Encrypt 等 CA 签发的 HTTPS 证书。该插件仅同步笔记内容，排除隐藏文件及系统目录，不适合需要完整文件系统镜像或依赖第三方云服务商（如 Dropbox、OneDrive）的用户。若你的 Nextcloud 服务器配置复杂或网络环境特殊，建议先测试连接再启用自动同步。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


