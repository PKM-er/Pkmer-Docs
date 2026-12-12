---
uid: 1796981887828002
title: "Obsidian 插件：Temporary Markdown Preview"
tags: ["文件管理", "效率工具", "编辑工具", "obsidian插件"]
description: "在临时标签页中预览拖拽进来的 Markdown 文件，需要时可将副本保存到你的仓库中。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Temporary Markdown Preview

> [!Note] 插件名片
> - 插件名称：Temporary Markdown Preview
> - 插件作者：kaka
> - 插件说明：在临时标签页中预览拖拽进来的 Markdown 文件，需要时可将副本保存到你的仓库中。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '效率工具', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kakak001/temporary-markdown-preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?temporary-markdown-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kakak001/temporary-markdown-preview/master/README.md)



## 概述

Temporary Markdown Preview 允许你将仓库外的本地 Markdown 文件直接拖入 Obsidian 窗口，在只读的临时标签页中即时预览内容。这一功能解决了在 Obsidian 中阅读外部文档需要手动复制粘贴或导入的繁琐流程，让你无需改变工作习惯即可快速查看笔记、文档或代码片段。预览过程完全独立于主仓库，关闭标签页后不会留下任何痕迹，确保了知识库的整洁与纯粹。

想象一下，你在浏览器中下载了一份技术白皮书的 Markdown 版本，或者同事通过邮件发送了一份会议记录。过去你可能需要将其保存为笔记再打开，而现在只需将其拖入 Obsidian 界面，即可立即阅读。如果阅读后发现内容有价值，你可以点击“保存到仓库”按钮，选择目标文件夹将其正式纳入知识库，并继续编辑；若只是临时查阅，直接关闭标签页即可，仓库中不会新增任何文件。

与常见的文件导入插件不同，该插件强调“临时性”与“非侵入式”。它不自动修改仓库结构，也不在后台同步数据，仅在用户明确指令下才写入副本。当保存的文件名与现有笔记冲突时，插件会自动添加编号后缀以避免覆盖，这一细节处理体现了对数据安全的重视。此外，插件仅读取本地文件，不上传笔记或发送使用数据，隐私保护机制较为完善。

需要注意的是，该插件仅支持桌面版 Obsidian，且依赖本地文件拖放操作，移动端用户无法使用。另外，虽然插件本身不联网，但预览时 Obsidian 可能会加载 Markdown 中引用的远程图片等资源，若文档包含大量外部链接，加载速度可能受网络影响。如果你需要批量导入文件或自动同步外部目录，此插件并非最佳选择，它更适合作为轻量级的临时阅读工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


