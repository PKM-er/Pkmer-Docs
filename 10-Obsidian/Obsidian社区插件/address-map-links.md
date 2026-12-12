---
uid: 1796981843622002
title: "Obsidian 插件：Address Map Links"
tags: ["地图与位置", "模板与链接处理", "界面优化", "obsidian插件"]
description: "在笔记中读取地址属性时，将其渲染为实时地图链接，且不会在笔记中存储任何内容。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Address Map Links

> [!Note] 插件名片
> - 插件名称：Address Map Links
> - 插件作者：Michael Naumov
> - 插件说明：在笔记中读取地址属性时，将其渲染为实时地图链接，且不会在笔记中存储任何内容。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['地图与位置', '模板与链接处理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mnaoumov/obsidian-address-map-links)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?address-map-links)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mnaoumov/obsidian-address-map-links/master/README.md)



## 概述

Address Map Links 旨在解决 Obsidian 中地址属性仅为纯文本、需手动复制至地图应用查看的痛点。该插件的核心功能是在阅读视图或实时预览模式下，自动识别笔记属性中名为 `homeAddress`、`workAddress` 或任意以 `Address` 结尾的对象，并在属性下方实时生成可点击的地图链接。它不依赖复杂的脚本，而是直接读取现有的地址数据，将静态文本转化为动态的导航入口，让用户无需离开笔记界面即可快速定位地理位置。

典型的使用场景包括管理个人通讯录或旅行日志。例如，在记录一位好友的信息时，若其属性中包含了 `homeAddress` 字段，插件会立即在下方显示一个标有“Home”的地图链接，点击即可在 Google Maps 中查看具体位置。另一个场景是规划行程，当笔记中记录了酒店的 `workAddress` 或临时住所地址时，即使只填写了城市和国家，插件也能生成有效的链接，方便随时查询周边交通或地标。

与同类插件相比，Address Map Links 的最大特色在于“零存储”机制。它不会将地图链接或坐标写入笔记文件，而是每次打开笔记时根据当前属性实时构建链接。这意味着如果地址信息发生修改，地图链接会即时更新，永远不会出现链接失效的情况。此外，它支持将 `city` 或 `country` 字段链接到具体的地点笔记，若该地点笔记被重命名，地图链接也会随之同步更新，保持了知识库内部链接的一致性。

需要注意的是，该插件仅适用于已在笔记属性中结构化存储地址信息的用户。如果你习惯在正文中随意书写地址，或者需要插件帮你搜索并自动填入坐标，那么它可能不是最佳选择，因为它不具备地理编码或搜索功能。此外，由于链接是实时生成的，禁用插件后笔记将恢复为纯文本属性，不会保留任何额外的地图标记，适合追求笔记文件干净、轻量化的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


