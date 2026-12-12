---
uid: 1796981852297004
title: "Obsidian 插件：Filename Sanitizer"
tags: ["文件管理", "编辑工具", "效率工具", "obsidian插件"]
description: "修复因同步或链接被拒而损坏的文件名，记录每一次变更日志，并为写作类插件提供文件名 API。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Filename Sanitizer

> [!Note] 插件名片
> - 插件名称：Filename Sanitizer
> - 插件作者：Johannes Kaindl
> - 插件说明：修复因同步或链接被拒而损坏的文件名，记录每一次变更日志，并为写作类插件提供文件名 API。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/johannes-kaindl/filename-sanitizer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?filename-sanitizer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/johannes-kaindl/filename-sanitizer/master/README.md)



## 概述

Filename Sanitizer 专为解决由脚本、LLM 或外部工具生成的文件名包含非法字符（如 `: ? * " < > | # ^ [ ]`）的问题。这些字符会导致 Obsidian Sync 在移动端拒绝同步，或破坏内部链接。该插件通过固定且可调整的规则自动重命名此类文件，确保文件名符合 Obsidian 规范，同时保持链接的完整性。它采用“静默时间”机制，仅在文件停止修改 5 秒后进行检查，避免干扰正在写入的文件，且承诺绝不覆盖或删除任何现有文件。

典型场景包括：当自动化工作流在 Vault 中生成名为 `Status: Draft.md` 的文件时，插件会将其重命名为 `Status — Draft.md`，并自动更新所有指向该文件的链接；或者当批量导入数据产生包含特殊符号的文件名时，插件会在后台静默修复，并在通知中简要说明变更，你只需点击通知即可查看详细日志。

相比同类插件，其特色在于提供了完整的审计追踪和开发者接口。每次重命名都会记录在按设备和月份划分的 `.jsonl` 日志文件中，包含来源、环境及可选的笔记开头内容，方便追溯是谁、在什么环境下创建了文件。此外，它为其他写作插件提供了 `sanitizeName` API，允许第三方插件在写入文件前调用此标准进行预检，确保生态内文件名的一致性。

使用前请注意，自动重命名功能依赖于 Obsidian 设置中的“自动更新内部链接”选项开启，否则插件仅填充审查列表而不执行重命名。在手机和平板设备上，默认不执行重命名操作以防止多设备竞争，需手动开启“此设备修复”开关。该插件不适合需要即时、无延迟重命名的场景，也不适合希望完全隐藏重命名历史或日志的用户，因为它坚持保留详细的变更日志且不会自动删除冲突文件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


