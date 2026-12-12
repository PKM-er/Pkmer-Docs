---
uid: 1796981847221000
title: "Obsidian 插件：ClipReplace"
tags: ["编辑工具", "效率工具", "自定义命令", "obsidian插件"]
description: "一条命令，将选中文本与剪贴板内容互换。[Clipboard Replace] - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ClipReplace

> [!Note] 插件名片
> - 插件名称：ClipReplace
> - 插件作者：pseudo
> - 插件说明：一条命令，将选中文本与剪贴板内容互换。[Clipboard Replace] - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '效率工具', '自定义命令', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/pseud0naut/clipreplace)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?clipreplace)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/pseud0naut/clipreplace/master/README.md)



## 概述

ClipReplace 旨在解决文本替换过程中繁琐的操作流程，其核心功能是让选中的文本与剪贴板内容在一条命令下完成互换。它专为修订工作流设计，当你已经拥有替换文本时，能立即将旧措辞保留在剪贴板中，无需临时笔记或二次复制。

例如，在修改论文时，若你已复制好新的句子，只需选中旧句子并运行命令，新句子会直接填入笔记，而旧句子会自动存入剪贴板。这样既完成了替换，又保留了原文以便随时回溯或再次使用，省去了手动删除、粘贴以及额外复制旧文本的多个步骤。

相比常规操作，ClipReplace 的特色在于其防御性的执行顺序：先读取剪贴板，再备份选中内容，最后执行替换。这种机制确保了即使操作中途出现剪贴板访问失败，笔记内容也不会被意外修改。此外，该插件完全本地运行，不发送任何数据，无遥测功能，也不发起网络请求，隐私安全性极高。

需要注意的是，该命令仅在编辑器存在非空选区时可用，若未选中文字则无法触发。它不适合需要批量替换或复杂正则匹配的场景，仅适用于单点文本的快速互换。对于依赖剪贴板历史记录插件的用户，需留意此操作会覆盖当前剪贴板内容，建议配合其他工具使用以保留更多历史数据。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


