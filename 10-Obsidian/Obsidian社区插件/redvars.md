---
uid: 1796981880804000
title: "Obsidian 插件：RedVars - Live Target Variables"
tags: ["编程与脚本", "安全与隐私", "效率工具", "obsidian插件"]
description: "可折叠侧边栏，用于填写黑客/安全相关的变量值（如 LHOST、RHOST、密码、哈希值等），这些值会在阅读视图的代码块中实时替换。点击复制按钮时，粘贴的是真实值，而非占位符。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：RedVars - Live Target Variables

> [!Note] 插件名片
> - 插件名称：RedVars - Live Target Variables
> - 插件作者：sideswipe
> - 插件说明：可折叠侧边栏，用于填写黑客/安全相关的变量值（如 LHOST、RHOST、密码、哈希值等），这些值会在阅读视图的代码块中实时替换。点击复制按钮时，粘贴的是真实值，而非占位符。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编程与脚本', '安全与隐私', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sideswipeishacking/redvars)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?redvars)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sideswipeishacking/redvars/master/README.md)



## 概述

RedVars 专为渗透测试和安全研究人员设计，旨在解决在笔记中频繁手动替换目标参数（如 IP、端口、哈希值）的繁琐问题。它提供一个可折叠的侧边面板，允许用户集中填写 LHOST、RHOST、密码等变量值。一旦填入，笔记代码块中的 `{{VAR}}` 占位符会在阅读视图下实时替换为真实值，无需重新加载页面，极大提升了工作流的连贯性。

典型场景如编写攻击脚本时，你只需在面板中更新一次目标 IP 和用户名，所有笔记中的 `evil-winrm -u {{USERNAME}} -i {{RHOST}}` 等命令会立即显示最新配置。若需复制命令，点击代码块复制按钮时，粘贴板中直接包含已替换的真实值，而非原始占位符，避免了手动查找替换的出错风险。

相比同类插件，RedVars 内置了覆盖 10 个安全类别的 70 多个常用变量，并支持创建自定义变量和分组。其“智能复制”功能能自动去除主题化代码块中的行号，确保粘贴内容干净可用。此外，变量状态通过颜色直观区分：已填充显示为绿色，空缺显示为橙色，帮助用户快速识别待填项。数据通过本地文件持久化保存，重启 Obsidian 后配置依然有效。

需要注意的是，该插件主要服务于安全测试场景，若你的笔记不涉及此类变量替换，则无需安装。虽然支持自定义变量，但核心体验依赖于阅读视图下的实时渲染，编辑视图下仍显示占位符。此外，由于插件未经过官方人工审查，建议在使用前确认其符合个人安全规范。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


