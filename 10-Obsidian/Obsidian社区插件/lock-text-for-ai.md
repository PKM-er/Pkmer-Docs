---
uid: 1796981862765000
title: "Obsidian 插件：Lock Text for AI"
tags: ["自动化与AI", "编辑工具", "效率工具", "obsidian插件"]
description: "用高亮标记已完成的章节，这样AI助手在编辑你的笔记时就不会改动它们。 - 此插件尚未由Obsidian官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Lock Text for AI

> [!Note] 插件名片
> - 插件名称：Lock Text for AI
> - 插件作者：袁杰
> - 插件说明：用高亮标记已完成的章节，这样AI助手在编辑你的笔记时就不会改动它们。 - 此插件尚未由Obsidian官方团队进行人工审核。
> - 插件分类：['自动化与AI', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/abysscat-yj/lock-text-for-ai)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?lock-text-for-ai)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/abysscat-yj/lock-text-for-ai/master/README.md)



## 概述

Lock Text for AI 旨在解决与 AI 助手反复协作修改笔记时，已定稿段落被反复“优化”的问题。其核心功能允许用户在编辑器中选中特定文本并锁定，锁定后的文字会显示浅绿底色和 🔒 图标。更重要的是，锁定标记直接写入 Markdown 源码，确保任何读取该文件的 AI 都能识别哪些内容是不可更改的。

典型使用场景如撰写技术文档或长篇报告。例如，你已确认某段代码解释无误，便将其锁定，随后让 AI 继续润色其余草稿；或者在审阅阶段，将最终定稿的摘要锁定，防止 AI 在后续调整语气时误改关键信息。这种机制让协作过程更加可控，避免了对已完成工作的重复劳动。

相比同类插件，Lock Text for AI 的特色在于其隐蔽性与兼容性。锁定标记利用 Obsidian 的注释语法，在阅读视图和导出结果中完全不可见，不影响最终成稿。此外，它能智能处理 CriticMarkup 批注，若选区切分批注，会自动扩大锁定范围以保护整条批注。对于使用 Claude Code 的用户，插件还提供可选的强制拦截钩子，能在 AI 执行编辑前硬性驳回对锁定内容的修改，提供比单纯指令更强的保障。

使用前需注意，锁定标记仅对读取源码的 AI 有效，若 AI 通过命令行脚本间接修改文件，或使用的是不遵循指令的其他 AI，则只能依赖规则约束，无法强制拦截。该插件不适合需要完全自动化、无人工干预的批量改写场景，也不适用于那些不希望笔记源码中保留任何额外标记、且对 AI 修改行为完全信任的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


