---
uid: 1796981895216000
title: "Obsidian 插件：Vivarium"
tags: ["编程与脚本", "第三方工具集成", "效率工具", "obsidian插件"]
description: "在画布上以实时磁贴的形式运行终端、编码代理和开发服务器。即使你关闭了 Obsidian，它们也会在 tmux 中继续运行。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vivarium

> [!Note] 插件名片
> - 插件名称：Vivarium
> - 插件作者：Daniel Bösch
> - 插件说明：在画布上以实时磁贴的形式运行终端、编码代理和开发服务器。即使你关闭了 Obsidian，它们也会在 tmux 中继续运行。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编程与脚本', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/encrux/vivarium)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vivarium)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/encrux/vivarium/master/README.md)



## 概述

Vivarium 将终端、编码代理和开发服务器转化为 Obsidian 画布上的实时磁贴，让你能在笔记界面直接运行命令并查看网页。其核心优势在于程序运行于 tmux 环境中，即使关闭 Obsidian 或重启电脑，这些程序依然保持运行状态，并在下次打开时自动恢复至中断前的状态，实现了工作流与笔记环境的无缝融合。

典型场景如前端开发：你可以创建一个磁贴运行 `npm run dev`，再拖入一个网页磁贴实时预览应用界面。若使用 Claude Code 等编码代理，它甚至能在画布上自动开启新的终端磁贴执行测试，或将当前对话分叉至新磁贴以尝试不同方案，无需切换窗口即可监控进程状态或调试代码。

相比传统终端插件，Vivarium 支持编码代理通过专用命令自主操作画布，例如自行添加程序磁贴或读取其他磁贴输出，极大提升了自动化开发体验。此外，画布缩放时磁贴标题保持清晰可读，便于在宏观视图下管理多个并行任务，这种将代码执行与可视化布局结合的能力在同类插件中较为独特。

需注意该插件仅支持 macOS 和 Linux，Windows 用户无法使用。由于项目主要依靠 AI 辅助快速构建，作者建议对 AI 生成代码敏感的用户谨慎使用。此外，磁贴文件会保存命令内容，切勿在命令中填入密钥等敏感信息，且同步至其他设备后需手动点击启动才能运行程序。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


