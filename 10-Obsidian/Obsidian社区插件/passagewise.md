---
uid: 1796981876788000
title: "Obsidian 插件：Passagewise"
tags: ["第三方工具集成", "数据处理", "效率工具", "移动端优化", "obsidian插件"]
description: "将电子书高亮导入到每本书对应的单个笔记中，自动去重，且不会覆盖你已有的内容。支持 Kindle、Kobo 和 KOReader 的导出文件。桌面端和移动端均可使用。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Passagewise

> [!Note] 插件名片
> - 插件名称：Passagewise
> - 插件作者：formchime
> - 插件说明：将电子书高亮导入到每本书对应的单个笔记中，自动去重，且不会覆盖你已有的内容。支持 Kindle、Kobo 和 KOReader 的导出文件。桌面端和移动端均可使用。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '数据处理', '效率工具', '移动端优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/formchime/passagewise)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?passagewise)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/formchime/passagewise/master/README.md)



## 概述

Passagewise 专为电子书读者设计，能将 Kindle、Kobo等设备的划线笔记自动导入 Obsidian。它遵循“一书一注”原则，为每本书生成独立笔记，并智能去重。最核心的机制是保护性导入：插件只追加新内容，绝不覆盖或修改你已写入的笔记文本，确保你的阅读笔记与个人批注安全共存。

想象你刚读完《傲慢与偏见》，从 Kindle 导出划线文件后，Passagewise 会自动创建对应笔记，将引文、页码和日期整齐排列。若你曾在笔记中写下“社会压力大于浪漫”的评论，再次导入新划线时，插件会精准定位到上次导入位置之后，将新内容追加在下方，而你的评论和自定义标题依然保持原位，不会被意外删除或移动。

相比其他导入插件，Passagewise 的最大特色在于对“用户内容”的绝对尊重。它通过独特的块 ID 机制识别已导入内容，即使你手动编辑了引文或调整了格式，插件也能准确判断哪些是旧数据。此外，它完全离线运行，不连接任何云端服务，隐私安全性极高，且支持多语言 Kindle 文件及多种阅读器格式。

需要注意的是，Kobo、KOReader 和 Moon+ Reader 的导入功能属于付费 Pro 版（一次性买断），而 Kindle 导入免费。该插件不适合需要频繁删除划线后彻底清除记录的用户，因为如果你手动删除了笔记中的某条划线，下次导入时它会被重新添加回来。此外，虽然支持移动端，但官方仅通过桌面模拟测试，未在真机上全面验证，重度移动用户建议先小范围试用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


