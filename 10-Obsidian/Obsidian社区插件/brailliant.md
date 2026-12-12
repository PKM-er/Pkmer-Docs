---
uid: 1796981845966009
title: "Obsidian 插件：Brailliant"
tags: ["图片与PDF", "样式与美化", "文字处理", "obsidian插件"]
description: "把图片变成鲜活的 Unicode 文本艺术，完全嵌入在你的笔记里。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Brailliant

> [!Note] 插件名片
> - 插件名称：Brailliant
> - 插件作者：MFaveri
> - 插件说明：把图片变成鲜活的 Unicode 文本艺术，完全嵌入在你的笔记里。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '样式与美化', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mfaveri/obsidian-brailliant)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?brailliant)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mfaveri/obsidian-brailliant/master/README.md)



## 概述

Brailliant 旨在解决笔记中嵌入图片带来的同步膨胀、导出失效及搜索缺失等痛点。它核心功能是将 PNG、JPG 等常见格式的图片转换为高密度的 Unicode 点阵或 ASCII 文本艺术，并可选择将颜色数据直接“烘焙”进文本中。转换后的结果纯粹是文本，能完美兼容全文搜索、版本控制及各类导出场景，彻底摆脱对二进制图片文件的依赖。

典型场景包括处理大量截图或图表时，将其转化为可检索的文本以便在笔记库中快速定位内容；或者在整理旧文档时，将内嵌图片转换为文本艺术，确保笔记在移动设备或纯文本环境中依然能直观展示图像内容，且无需担心附件丢失。

相比同类插件，Brailliant 支持 Floyd–Steinberg 抖动算法以优化照片色调，并提供内置的 Canvas 缩放查看器，方便在阅读模式下调整细节。其特色在于支持全库替换，转换时会自动更新笔记中所有引用该图片的位置。此外，它具备安全删除机制，仅在确认颜色数据已完整嵌入文本后，才允许自动将原图移入回收站，防止数据不可逆丢失。

使用前需注意，该插件目前处于社区待审核状态，需手动安装或等待上架。它不适合对图像像素级保真度有极高要求的需求，因为本质是文本近似。若你依赖图片进行复杂的后期编辑或需要无损原图存储，此插件并非理想选择，它更适用于追求笔记便携性与纯文本工作流的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


