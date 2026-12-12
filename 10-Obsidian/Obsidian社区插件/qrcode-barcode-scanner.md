---
uid: 1796981879824008
title: "Obsidian 插件：QR Code and Barcode Scanner"
tags: ["图片与PDF", "数据处理", "效率工具", "obsidian插件"]
description: "读取你仓库中图片里的二维码和条形码，并将解码后的文本插入到笔记中。扫描过程在本地设备上运行。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：QR Code and Barcode Scanner

> [!Note] 插件名片
> - 插件名称：QR Code and Barcode Scanner
> - 插件作者：QR Code AI
> - 插件说明：读取你仓库中图片里的二维码和条形码，并将解码后的文本插入到笔记中。扫描过程在本地设备上运行。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图片与PDF', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/qrcode-ai-com/qrcode-barcode-scanner-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?qrcode-barcode-scanner)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/qrcode-ai-com/qrcode-barcode-scanner-obsidian/master/README.md)



## 概述

QR Code and Barcode Scanner 解决了在 Obsidian 中无法直接读取图片内二维码或条形码的痛点。其核心功能是识别库（Vault）中图片文件里的二维码和条形码，并将解码后的文本内容直接插入到当前笔记中。整个过程完全在本地设备运行，无需依赖外部服务，实现了从图像数据到文本信息的无缝转换，让静态图片中的隐藏信息变得可编辑、可搜索。

典型的使用场景包括整理包含大量票据或标签的笔记。例如，当你扫描了一张带有商品条形码的收据图片并插入笔记时，该插件可以自动提取条形码对应的数字编码，方便后续进行库存管理或数据录入。另一个例子是处理包含会议二维码的截图，插件能迅速将二维码背后的链接或文本提取出来，避免手动输入错误或无法识别的情况，极大提升了信息提取的效率。

相比同类插件，该工具的最大特色在于其隐私安全性与独立性。它使用内置的 WebAssembly 引擎在本地执行扫描，不发起任何网络请求，也绝不会自动打开解码后的链接。这意味着你的数据完全保留在设备内部，不存在上传至云端的风险。这种纯本地化的处理方式，对于注重隐私保护或处理敏感信息的用户来说，是一个显著的优势，确保了数据主权完全掌握在用户手中。

使用前需注意，该插件仅适用于识别图片文件中的码，不支持实时摄像头扫描。如果你需要的是生成二维码或条形码的功能，或者希望直接通过相机实时扫码，那么此插件并不适合你的需求。此外，由于解码结果直接插入笔记，建议在使用前确认当前笔记的编辑状态，以免意外覆盖内容。对于主要依赖网络在线解码服务的用户，可能需要适应这种完全离线的操作模式。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


