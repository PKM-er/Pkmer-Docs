---
uid: 1796981862669000
title: "Obsidian 插件：Local Market Installer"
tags: ["效率工具", "文件管理", "第三方工具集成", "obsidian插件"]
description: "从本地插件市场安装和更新插件。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Local Market Installer

> [!Note] 插件名片
> - 插件名称：Local Market Installer
> - 插件作者：ekansrm
> - 插件说明：从本地插件市场安装和更新插件。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['效率工具', '文件管理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ekansrm/obsidian-plugin-market)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?local-plugin-market)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ekansrm/obsidian-plugin-market/master/README.md)



## 概述

Local Market Installer 是一款专为局域网环境设计的 Obsidian 插件安装器。它通过扫描市场服务器生成的二维码，或直接粘贴安装链接，从本地网络中的插件市场下载并安装插件。该工具的核心价值在于简化了私有插件的分发流程，无需依赖公共社区目录，即可在受信任的内网环境中快速部署自定义或内部开发的插件，同时支持对已安装插件进行版本更新。

典型使用场景包括团队内部共享自研插件，或个人在多台设备间同步特定工作流插件。例如，开发者在局域网内运行市场服务器并生成二维码，其他成员只需在 Obsidian 中运行“扫码安装插件”命令，用手机摄像头扫描屏幕上的二维码，即可自动获取插件文件并完成安装。若摄像头不可用，也可直接复制安装链接粘贴至剪贴板进行安装，整个过程无需手动下载和配置文件路径。

相比传统的社区插件市场，该插件的最大特色在于其安全性与本地化控制。它在写入文件前会对每个文件进行 SHA-256 哈希校验，确保下载内容的完整性。此外，它具备完善的备份机制，在安装前自动保留最近三个版本的插件备份，并智能保留现有的 `data.json` 配置文件，仅清理旧版本残留文件。这种设计使得插件更新过程更加安全，降低了因更新失败导致数据丢失或配置重置的风险。

需要注意的是，该插件仅适用于可信任的局域网或 Tailscale 等私有网络环境，严禁将市场服务器暴露于公共互联网，因为默认未启用身份认证。此外，该插件无法自我更新，需通过社区插件更新器或手动方式升级。如果你需要安装公共社区目录中的通用插件，或希望插件具备自动联网更新能力，则不适合使用此工具，它主要服务于有私有化部署需求的特定场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


