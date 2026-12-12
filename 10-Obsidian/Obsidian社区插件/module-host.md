---
uid: 1796981868029000
title: "Obsidian 插件：Module Host"
tags: ["编程与脚本", "文件管理", "安全与隐私", "obsidian插件"]
description: "从你的仓库中加载并热重载独立的本地 JavaScript 模块，支持生命周期清理和密钥存储。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Module Host

> [!Note] 插件名片
> - 插件名称：Module Host
> - 插件作者：1653lin4
> - 插件说明：从你的仓库中加载并热重载独立的本地 JavaScript 模块，支持生命周期清理和密钥存储。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编程与脚本', '文件管理', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/1653lin4/module-host)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?module-host)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/1653lin4/module-host/master/README.md)



## 概述

Module Host 是一款专为 Obsidian 设计的本地 JavaScript 模块宿主，核心功能是允许用户直接从仓库中加载并热重载独立的 `*plugin.js` 或 `*plugin.mjs` 文件。它采用零依赖的微内核架构，无需任何构建步骤即可运行本地代码，并提供了完善的生命周期管理，确保在模块卸载或重载时能自动清理监听器和资源，避免内存泄漏。

典型使用场景包括快速开发自定义工具或调试脚本。例如，你可以编写一个监听文件打开事件并更新状态栏信息的模块，修改代码后只需执行“热重载”命令即可立即看到效果，无需重启 Obsidian。另一个例子是利用其 SecretStore 功能，安全地调用存储在系统钥匙串中的 API 密钥，实现与外部服务的交互，而无需在代码中硬编码敏感信息。

相比其他插件，Module Host 的最大特色在于其“无沙箱”的全权限执行模式，模块可直接访问 Obsidian API 和宿主服务，灵活性极高。此外，它集成了 Obsidian 原生的 SecretStorage，确保明文密钥绝不会被写入配置文件，缺失密钥时会快速失败而非报错崩溃。插件还具备自动双语 UI 适配能力，能根据系统语言自动切换设置和提示文本，对中文用户非常友好。

使用前需注意，该插件仅支持桌面端，且模块拥有与常规插件相同的完全权限，没有沙箱隔离。因此，绝对不要加载来源不明或未经审计的代码，以防止数据泄露或恶意操作。它不适合需要严格隔离运行环境、或希望限制模块访问权限的场景，也不适用于移动端用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


