---
uid: 1796981877075000
title: "Obsidian 插件：PDF Margin Notes"
tags: ["图片与PDF", "编辑工具", "文字处理", "obsidian插件"]
description: "高亮PDF文本、绘制矩形框，并将可编辑的页边笔记同步为Markdown格式。 - 此插件尚未经过Obsidian官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PDF Margin Notes

> [!Note] 插件名片
> - 插件名称：PDF Margin Notes
> - 插件作者：Shuliang LI
> - 插件说明：高亮PDF文本、绘制矩形框，并将可编辑的页边笔记同步为Markdown格式。 - 此插件尚未经过Obsidian官方团队的人工审核。
> - 插件分类：['图片与PDF', '编辑工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lsl00/obsidian-margin-notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pdf-margin-notes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lsl00/obsidian-margin-notes/master/README.md)



## 概述

PDF Margin Notes 让笔记与 PDF 原文紧密关联，核心在于将批注同步为 Markdown 文件。你可以高亮文本、绘制矩形框选图表，并为每处标记添加可编辑的笔记。这些笔记以卡片形式悬浮在 PDF 页边，通过连线直观指向对应位置，让你在阅读时能即时看到上下文，无需在 PDF 和笔记软件间反复切换。

典型场景如阅读学术论文时，选中关键公式高亮并添加推导笔记，页边卡片会实时显示你的思考；或者框选一张复杂图表，在 Markdown 中通过坐标链接引用它，鼠标悬停即可预览原图裁剪区域。这种“边读边记、笔记随行”的体验，特别适合需要深度理解长文档或进行文献综述的用户，让批注不再孤立存在。

相比传统 PDF 阅读器，该插件的独特优势在于其原生 Markdown 集成能力。批注数据存储在 Vault 内的 `.annotations.md` 文件中，拥有稳定块 ID，这意味着你可以像普通笔记一样链接、引用或同步这些批注。此外，它支持反向高亮，当你在其他笔记中引用 PDF 片段时，源文件中的对应位置会自动高亮，实现了双向的知识网络连接。

使用前需注意，该插件目前主要在桌面端测试，移动端体验未经验证，若你重度依赖手机阅读，可能需先确认兼容性。另外，它要求保持 PDF 文件路径一致以实现同步，若使用 WebDAV 等远程同步，需确保各设备上的 PDF 版本和路径完全相同。对于仅需简单高亮、不需要将批注融入 Vault 知识网络的用户，原生 PDF 功能或许已足够，无需引入此插件的额外复杂度。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


