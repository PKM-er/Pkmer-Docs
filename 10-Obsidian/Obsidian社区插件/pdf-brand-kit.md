---
uid: 1796981877028000
title: "Obsidian 插件：PDF Brand Kit"
tags: ["图片与PDF", "样式与美化", "模板与链接处理", "obsidian插件"]
description: "将存储在仓库中的可复用品牌套件（Logo、配色、页眉、页脚、页码、水印）一键应用到任意 PDF 上。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PDF Brand Kit

> [!Note] 插件名片
> - 插件名称：PDF Brand Kit
> - 插件作者：noah-tran
> - 插件说明：将存储在仓库中的可复用品牌套件（Logo、配色、页眉、页脚、页码、水印）一键应用到任意 PDF 上。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '样式与美化', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/noah-tran/pdf-brand-kit)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pdf-brand-kit)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/noah-tran/pdf-brand-kit/master/README.md)



## 概述

PDF Brand Kit 允许用户将存储在 Obsidian 库中的品牌套件直接“盖印”到任意 PDF 文件上。该套件包含 Logo、配色方案、字体、页眉页脚文本、页码、水印以及可选的信头或封面页。用户只需使用现有的工具将笔记导出为 PDF，随后对该文件执行“Stamp with brand kit”命令即可。插件会在原文件旁生成一份带有品牌元素的副本，同时完整保留原 PDF 中的书签、内部链接及元数据，甚至支持处理受密码保护或数字签名的文档。

典型场景包括为发送给客户的提案添加统一的公司标识。例如，你可以创建一个包含公司 Logo、标准色和“机密”水印的套件，每次导出报价单 PDF 后，一键应用该套件，确保所有对外文档风格一致且带有版权保护标识。另一个场景是制作带有自定义信头的正式信函，通过设置信头 PDF 作为底层背景，让每一页都自动显示公司抬头，无需手动调整排版。

相比其他 PDF 编辑工具，该插件的核心特色在于品牌套件是以纯文本文件形式存在于 Obsidian 库中。这意味着套件本身就是一个文件夹，包含配置笔记和资源文件，可以轻松通过 Git 或云盘同步、版本控制及团队共享。此外，它提供了精细的排版控制，如“收缩内容以腾出空间”功能，能自动缩放正文以避免页眉页脚重叠，并支持偶数页镜像布局，满足专业印刷级的排版需求。

使用前需注意，该插件仅适用于已存在于库中的 PDF，且对手机和平板端的支持有限。它不负责 PDF 的生成，因此若你的导出插件自带页眉页脚，需先关闭以避免冲突。不适合需要频繁修改 PDF 正文内容、复杂交互式表单编辑，或希望直接在移动端实时预览并微调排版细节的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


