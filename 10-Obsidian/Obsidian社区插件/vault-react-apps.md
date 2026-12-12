---
uid: 1796981894309005
title: "Obsidian 插件：Vault React Apps"
tags: ["文件管理", "界面优化", "第三方工具集成", "obsidian插件"]
description: "在文件树中，将仓库里的 React 应用文件夹显示为单个应用项，并能在 Obsidian 标签页中无缝打开。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault React Apps

> [!Note] 插件名片
> - 插件名称：Vault React Apps
> - 插件作者：Dan
> - 插件说明：在文件树中，将仓库里的 React 应用文件夹显示为单个应用项，并能在 Obsidian 标签页中无缝打开。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '界面优化', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/doozydan/obsidian-vault-react-apps)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-react-apps)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/doozydan/obsidian-vault-react-apps/master/README.md)



## 概述

Vault React Apps 允许将完整的 React 或 Web 应用程序直接存储在 Obsidian 库中，并作为原生标签页运行。它解决了在笔记软件中嵌入复杂交互应用时的界面割裂问题，核心功能是将 React 项目目录在文件树中折叠为带有自定义图标的单一应用条目。点击该条目后，应用会在无缝的全屏标签页中打开，提供带有标题和路径面包屑的原生体验，让代码项目与 Markdown 笔记在视觉上和操作上融为一体，无需切换浏览器或外部编辑器。

典型场景包括构建个人数据仪表盘或交互式笔记工具。例如，你可以将一个用于可视化阅读进度的 React 应用放在库中，它通过插件提供的双向桥接实时同步 Markdown 笔记内容，实现数据与界面的即时联动。另一个例子是开发内部使用的 Google Sheets 数据看板，利用插件的安全代理机制绕过跨域限制，直接调用 Google 服务 API，将数据以图表形式展示在 Obsidian 标签页中，既安全又便捷。

相比其他仅支持静态预览的插件，其特色在于强大的双向通信能力。它不仅支持通过 postMessage 实现库内 Markdown 文件与嵌入应用的实时同步，还内置了安全请求代理，利用 Obsidian 原生 API 处理 CORS 问题，并支持生成 Google 服务账户令牌进行 JWT 签名，从而安全地集成 Sheets 和 Drive 数据。此外，它具备热重载功能，文件变更时可自动刷新视图，且支持右键切换以查看或隐藏底层项目文件及 node_modules 目录，兼顾了开发者调试需求与普通用户的整洁体验。

使用前需注意，该插件主要面向需要运行完整前端应用的用户，若仅展示静态 HTML 或简单脚本，可能显得功能冗余。它依赖于 npm 进行构建，因此不适合完全不懂前端工程化流程或希望零配置直接使用的纯笔记用户。此外，由于涉及外部 API 调用和令牌生成，请确保正确配置相关密钥以保障数据安全。该插件未通过 Obsidian 官方人工审核，建议在重要库中备份数据后再启用，以避免潜在兼容性问题。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


