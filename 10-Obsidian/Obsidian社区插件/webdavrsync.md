---
uid: 1796981895428000
title: "Obsidian 插件：WebDAVrSync"
tags: ["备份与恢复", "文件管理", "第三方工具集成", "安全与隐私", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：WebDAVrSync

> [!Note] 插件名片
> - 插件名称：WebDAVrSync
> - 插件作者：Eton Xie
> - 插件说明：
> - 插件分类：['备份与恢复', '文件管理', '第三方工具集成', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/xztjhs/WebDAVrSync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?webdavrsync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/xztjhs/WebDAVrSync/master/README.md)



## 概述

WebDAVrSync 是一款轻量级双向同步工具，旨在解决 Obsidian 用户依赖专有云服务的痛点。它通过标准 WebDAV 协议连接 Nextcloud、ownCloud 等自建服务器，实现笔记库与远端数据的双向上传、下载与删除。该插件无需构建步骤且无第三方运行时依赖，核心功能聚焦于数据同步本身，同时提供手动、定时及编辑停止后自动触发等多种同步机制，确保数据在本地与云端之间保持一致。

典型场景包括个人知识管理者的多设备同步，例如在笔记本电脑上编辑笔记后，插件会在停止编辑几秒后自动将变更同步至 WebDAV 服务器，手机或其他电脑即可获取最新内容。另一个场景是配置迁移，当更换新电脑时，用户可利用其“加密插件配置与密钥备份”功能，将旧设备中各插件的 `data.json` 及 Copilot 等插件存储在系统 Keychain 中的 API 密钥加密打包上传，在新设备上解密恢复，避免手动重新配置繁琐的插件参数和密钥。

相比同类插件，WebDAVrSync 的特色在于“只增不删”的回收站存档机制与深度加密备份。默认情况下，本地回收站文件会同步至远端，且清空本地回收站不会删除远端备份，若远端文件意外丢失可从本地恢复，形成真正的安全网。此外，它支持逐字节校验同尺寸文件以减少误报冲突，并提供灵活的 glob 忽略规则。其加密备份功能采用 AES-256-GCM 算法，专门解决普通同步无法覆盖系统密钥库中敏感信息的问题，是同类轻量同步插件中较少见的深度配置保护能力。

使用需注意，该插件目前仅支持桌面端，移动端兼容性未经验证。它不实现跨设备文件锁，若两台设备同时编辑同一文件，默认策略为保留双方版本并生成冲突副本，建议避免并发编辑。此外，WebDAV 密码以明文形式存储于插件本地配置中，该目录始终被排除在同步之外。对于需要实时协同编辑、复杂版本控制或依赖 S3/OneDrive 等专有协议的用户，此插件可能不适用；若仓库中已启用 Remotely Save 等其他同步插件，务必先停用以免产生数据冲突。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


