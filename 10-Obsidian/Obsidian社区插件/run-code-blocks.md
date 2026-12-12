---
uid: 1796981882345000
title: "Obsidian 插件：Run Code Blocks"
tags: ["编程与脚本", "效率工具", "编辑工具", "obsidian插件"]
description: "给代码块加个“运行”按钮，点一下就能在下方直接看输出结果，支持 JavaScript、Python、Shell 等语言。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Run Code Blocks

> [!Note] 插件名片
> - 插件名称：Run Code Blocks
> - 插件作者：siulved54
> - 插件说明：给代码块加个“运行”按钮，点一下就能在下方直接看输出结果，支持 JavaScript、Python、Shell 等语言。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编程与脚本', '效率工具', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/perezamadorluisenrique-gif/run-code-blocks)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?run-code-blocks)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/perezamadorluisenrique-gif/run-code-blocks/master/README.md)



## 概述

Run Code Blocks 为笔记中的代码块添加“运行”按钮，支持 JavaScript、Python、Shell 等多种语言。点击按钮后，代码会在本地执行，输出结果直接显示在代码块下方，无需切换终端。该插件利用系统已安装的对应解释器或编译器运行代码，并实时反馈执行状态，如完成、报错或超时，让笔记成为可交互的轻量级实验环境。

典型场景包括快速验证算法逻辑或调试脚本。例如，在记录 Python 数据处理思路时，直接运行代码块查看中间变量输出，确认逻辑无误后再保存笔记；或在整理 Shell 命令笔记时，测试命令在特定环境下的实际效果，避免记忆偏差。这种“边写边测”的方式能显著减少从笔记到终端的上下文切换成本。

相比同类插件，其核心优势在于对进程生命周期的精细控制。运行按钮会变为“停止”，能真正终止脚本及其启动的子进程，防止后台服务或 sleep 命令残留。此外，插件内置 30 秒默认超时和输出长度限制，防止意外死循环或海量输出卡死界面。它不依赖云端沙箱，完全在本地运行，且首次运行时会明确提示权限风险，确保用户知情同意。

需注意，代码以当前用户权限运行，拥有读写文件及网络访问能力，因此仅建议运行自己编写或完全信任的代码，切勿执行来源不明的笔记内容。该插件仅支持桌面端，移动端因缺乏子进程支持无法使用。如果你需要的是完全隔离的云端沙箱执行，或无需本地安装任何语言运行环境，此插件可能不符合需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


