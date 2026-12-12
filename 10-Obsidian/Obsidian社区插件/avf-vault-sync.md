---
uid: 1796981845183007
title: "Obsidian 插件：AVF Vault Sync"
tags: ["文件管理", "安全与隐私", "备份与恢复", "移动端优化", "obsidian插件"]
description: "通过 Android 手机上的 Debian 服务器，利用谷歌的 Android 虚拟化框架（AVF），同步加密的笔记、画布和附件。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AVF Vault Sync

> [!Note] 插件名片
> - 插件名称：AVF Vault Sync
> - 插件作者：swallowkor
> - 插件说明：通过 Android 手机上的 Debian 服务器，利用谷歌的 Android 虚拟化框架（AVF），同步加密的笔记、画布和附件。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '安全与隐私', '备份与恢复', '移动端优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/swallowkor/AVF-Vault-Sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?avf-vault-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/swallowkor/AVF-Vault-Sync/master/README.md)



## 概述

AVF Vault Sync 旨在解决本地网络内 Obsidian 笔记的同步问题，核心功能是通过运行在 Android 手机上的 Debian虚拟机搭建私有同步服务器。它利用 Google 的 Android 虚拟化框架（AVF），将手机作为服务器节点，对笔记路径和内容进行加密传输。一旦配置完成，服务器和插件即可在离线状态下工作，确保数据仅在你自己的设备间流转，无需依赖云端服务。

典型使用场景包括多设备间的无缝协作。例如，你可以在笔记本电脑上撰写笔记，随后在平板电脑或手机上打开 Obsidian 查看最新内容；或者在平板上编辑画布和附件，同步完成后关闭设备，稍后在电脑上继续工作。每个客户端都会独立地从服务器获取更新，即使手机上的 Obsidian 应用处于关闭状态，只要 AVF 虚拟机在运行，其他设备仍能正常同步。

相比依赖云端的同步插件，AVF Vault Sync 的最大特色是数据完全由用户自托管，隐私性极高。它支持在 Wi-Fi 环境下通过 Android 网关技术，让局域网内的电脑访问手机内部的 Debian 服务器，解决了部分网络环境下设备无法直接互通的问题。此外，该插件具备离线批准新设备的能力，且服务器支持自动更新机制，能在不丢失现有数据的情况下升级版本。

需要注意的是，该插件目前仅在 Galaxy S26+ 上经过测试，长期后台运行、锁屏恢复及无互联网热点场景尚待验证。它不适合需要跨互联网远程同步的用户，因为服务器必须保持在线且可达。此外，初始设置涉及在手机上配置 Debian 环境和终端命令，对有一定技术背景的用户更友好，纯小白用户可能会觉得门槛较高。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


