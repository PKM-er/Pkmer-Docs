---
uid: 1796981857235000
title: "Obsidian 插件：IME Format Guard"
tags: ["编辑工具", "文字处理", "效率工具", "obsidian插件"]
description: "在输入法组合输入时切换粗体或斜体，防止出现重复字符。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：IME Format Guard

> [!Note] 插件名片
> - 插件名称：IME Format Guard
> - 插件作者：Jinhan
> - 插件说明：在输入法组合输入时切换粗体或斜体，防止出现重复字符。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/go-jinhan/obsidian-ime-format-guard)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ime-format-guard)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/go-jinhan/obsidian-ime-format-guard/master/README.md)



## 概述

IME Format Guard 专门解决在中文或韩文输入法组合阶段切换加粗或斜体格式时，导致末尾字符重复出现的特定问题。它通过拦截 Obsidian 原有的格式命令，检测当前是否处于输入法组合状态。若正在组合，插件会暂停执行，等待输入法正式提交文本后再应用格式；若未组合，则立即执行。这种机制确保了格式标记准确包裹最终确定的文本，避免了因时序冲突产生的多余字符。

典型场景发生在快速输入韩语或中文后，习惯性地直接按下 Cmd+B 或 Cmd+I 进行排版。例如，输入“안녕”后未停顿直接加粗，原本可能产生错误的重复字符，使用该插件后能确保生成标准的 `**안녕**`。这特别适用于需要频繁在输入与格式切换间快速操作的用户，无需改变现有的快捷键习惯，只需在输入完成后正常触发格式命令即可。

相比其他通用修复方案，该插件不猜测或自动删除重复字符，也不模糊编辑器焦点，因此能完美保留用户有意输入的重复内容（如“녕녕”）。它仅针对加粗和斜体命令生效，不涉及高亮、代码块或链接等其他格式。此外，插件具备智能取消机制，若 1.5 秒内输入法未提交，或用户切换文件、失去焦点，待执行的格式命令会自动取消，防止误操作。

需要注意的是，该插件目前仅验证了 macOS 系统下的韩语输入法，Windows、Linux 及其他输入法兼容性未经测试，且不支持移动端。它仅修复加粗和斜体问题，无法解决其他 CJK 编辑异常。若遇到超时提示，需按右方向键确认输入后重试。对于不需要处理输入法组合冲突的用户，或希望解决更广泛 CJK 编辑问题的场景，此插件并非通用解决方案，建议保持原有工作流。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


