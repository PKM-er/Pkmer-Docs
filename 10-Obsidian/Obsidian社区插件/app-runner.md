---
uid: 1796981844464000
title: "Obsidian 插件：App Runner"
tags: ["第三方工具集成", "效率工具", "自定义命令", "obsidian插件"]
description: "通过启动命令注册本地应用，在标签页中打开它们，并在最后一个标签页关闭时停止应用。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：App Runner

> [!Note] 插件名片
> - 插件名称：App Runner
> - 插件作者：Dan
> - 插件说明：通过启动命令注册本地应用，在标签页中打开它们，并在最后一个标签页关闭时停止应用。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '效率工具', '自定义命令', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/danrfletcher/obsidian-app-runner)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?app-runner)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/danrfletcher/obsidian-app-runner/master/README.md)



## 概述

App Runner 是一款专为 macOS 桌面端设计的 Obsidian 插件，旨在解决在笔记应用中管理本地开发应用启动与停止的繁琐问题。其核心功能允许用户注册带有启动命令的本地应用，并通过 Obsidian 标签页直接打开这些应用。当所有相关标签页关闭时，插件会自动停止对应应用，实现了开发环境与笔记工作流的无缝整合，无需频繁切换终端窗口。

典型的使用场景包括快速启动本地 Web 开发服务器或调试工具。例如，你可以注册一个名为 "Dev Server" 的项目，配置其启动命令为 `npm run dev`。在 Obsidian 中执行 "Open Dev Server" 命令后，插件会在后台启动服务，自动探测本地端口并在新标签页中打开浏览器视图。当你关闭该标签页时，插件会自动终止进程，确保资源释放，避免端口占用或内存泄漏。

相比同类插件，App Runner 具备更精细的进程管理能力。它通过记录进程组 ID 和启动时间，确保只终止由插件启动的进程，避免误杀其他同名应用。此外，它支持自动探测本地回环地址的可用端口，并在多端口情况下记忆用户选择。日志系统会将标准输出和错误信息保存至指定目录，方便排查启动失败原因，且仅允许访问 127.0.0.1 等本地地址，保障了安全性。

需要注意的是，该插件目前仍处于开发阶段，仅支持 macOS 系统。它无法终止通过 `setsid` 等方式脱离进程组的子进程，这类“孤儿”进程在停止命令后仍可能存活。此外，插件依赖登录 Shell 的环境变量，若启动命令依赖特定路径（如 nvm 管理的 Node.js），需确保 Shell 配置正确。对于需要远程访问或非本地回环地址的应用，该插件并不适用，也不适合用于管理需要复杂交互或长时运行且需手动干预的系统服务。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


