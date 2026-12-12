---
uid: 1796981843622010
title: "Obsidian 插件：ADO Wiki Converter"
tags: ["第三方工具集成", "文字处理", "模板与链接处理", "obsidian插件"]
description: "将图片嵌入转换为标准 Markdown 链接，让笔记在 Obsidian 和 Azure DevOps 维基中都能正常渲染。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ADO Wiki Converter

> [!Note] 插件名片
> - 插件名称：ADO Wiki Converter
> - 插件作者：Mike Lister
> - 插件说明：将图片嵌入转换为标准 Markdown 链接，让笔记在 Obsidian 和 Azure DevOps 维基中都能正常渲染。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文字处理', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mdlister/Obsidian-to-Azure-Devops)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ado-wiki-converter)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mdlister/Obsidian-to-Azure-Devops/master/README.md)



## 概述

ADO Wiki Converter 专为在 Obsidian 中编写 Azure DevOps 维基的用户设计，核心功能是解决 Obsidian 私有语法与 ADO 标准 Markdown 不兼容的问题。它自动将 Obsidian 特有的图片嵌入 `![[image.png]]` 和双链 `[[Note]]` 转换为标准 Markdown 链接，确保笔记在两个平台都能正常渲染和跳转，无需手动修改代码。

典型场景包括日常写作和旧库迁移。例如，当你直接粘贴或拖拽图片时，插件会自动保存附件并生成兼容链接；若需处理历史笔记，可一键转换当前页面的图片链接。此外，通过“Prepare for ADO”功能，它能批量重命名页面、文件夹及图片以符合 ADO 规范，并将 Callout 转换为标准引用块，且操作前会逐页预览变更，让你确认无误后再执行。

相比其他仅做简单文本替换的工具，该插件具备完整的“准备”流程，能智能处理文件重命名冲突、修复断链，并支持将 Callout 还原回 Obsidian 格式，实现双向兼容。它严格遵循本地优先原则，不发起任何网络请求，不收集用户数据，所有操作仅针对本地 Vault 文件，隐私安全性极高。

使用前请注意，该插件仅适用于从 Git 仓库克隆并作为 Vault 打开的代码维基，不适用于普通个人笔记库。最关键的是，执行“Prepare”操作会重命名文件，此操作无法通过撤销键恢复，因此务必在运行前提交 Git 版本，以防数据丢失或难以回溯。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


