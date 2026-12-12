---
uid: 1796981852077003
title: "Obsidian 插件：Feishu Wiki Sync Double"
tags: ["第三方工具集成", "文件管理", "效率工具", "备份与恢复", "obsidian插件"]
description: "将 Obsidian 笔记与多个飞书知识库同步：支持关注共享知识库和单篇文档，追踪更新，一键拉取变更，并将你的笔记发布为飞书文档。这是 feishu-wiki-sync 的增强版分支。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Feishu Wiki Sync Double

> [!Note] 插件名片
> - 插件名称：Feishu Wiki Sync Double
> - 插件作者：Chris James
> - 插件说明：将 Obsidian 笔记与多个飞书知识库同步：支持关注共享知识库和单篇文档，追踪更新，一键拉取变更，并将你的笔记发布为飞书文档。这是 feishu-wiki-sync 的增强版分支。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '效率工具', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/wsa0227/feishu-sync-double)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?feishu-sync-double)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/wsa0227/feishu-sync-double/master/README.md)



## 概述

Feishu Wiki Sync Double 将 Obsidian 笔记与飞书知识库进行双向同步，核心功能是支持同时管理多个飞书空间。它允许用户粘贴分享链接，将整棵目录树、正文及图片一键拉取为本地 Markdown 文件。无论是只读的他人知识库，还是自己拥有的文档，都能通过状态栏面板统一查看同步状态，实现从“手动复制粘贴”到“自动化同步”的转变，让飞书内容无缝融入个人知识管理体系。

典型场景包括跟进同事或朋友持续更新的公开知识库，以及同步单篇分享文档。例如，你可以将十几个关注的技术博客或团队文档库一次性接入，当远端有更新时，插件会标记变化，你只需点击“拉取”即可获取最新内容。对于朋友发送的单篇 `/docx/` 链接，插件也能独立同步，并将飞书特有的高亮块自动转换为 Obsidian 的 Callout 格式，保持阅读体验一致。

相比上游版本，该插件最大的特色是“多库并行管理”与“误推拦截”。它解决了旧版每次换库都要重新配置、且容易向只读库误发上传请求的问题。现在，添加新库像加书签一样简单，且推送操作在只读库上会被自动拦截。此外，它增强了图片下载能力，即使飞书关闭了素材下载权限，也能通过官方预览端点获取原图，确保带图文档完整落地。

使用前需注意，该插件仅支持 Obsidian 桌面版及中国版飞书，需在飞书开放平台创建自建应用并授权，初始配置约需 5-10 分钟。它目前不同步表格、多维表格或 PDF 附件，且冲突处理需手动合并副本。如果你主要使用国际版 Lark，或依赖飞书多维表格作为核心数据源，此插件并不适合。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


