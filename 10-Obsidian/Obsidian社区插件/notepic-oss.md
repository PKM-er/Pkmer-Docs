---
uid: 1786577080998003
title: 'Obsidian 插件：NotePic'
tags: ['图片与PDF', '第三方工具集成', '编辑工具', '效率工具', 'obsidian插件']
description: '在 Obsidian 里调整图片尺寸和对齐方式、保存外链图片副本、检查附件引用。发布时，可将选中的图片上传到 S3 兼容存储并自动换链。'
author: Luhui Dev
type: auto
draft: false
editable: false
modified: 20261229200239
---

# Obsidian 插件：NotePic

> [!Note] 插件名片
> - 插件名称：NotePic
> - 插件作者：Luhui Dev
> - 插件说明：在 Obsidian 里调整图片尺寸和对齐方式、保存外链图片副本、检查附件引用。发布时，可将选中的图片上传到 S3 兼容存储并自动换链。
> - 插件分类：['图片与PDF', '第三方工具集成', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[NotePic for Obsidian](https://github.com/Luhui-Dev/NotePic-Obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?notepic-oss)
> - 自述文件：[中文使用说明](https://github.com/Luhui-Dev/NotePic-Obsidian/blob/main/README.zh-CN.md)

## 安装与使用

NotePic 原名 NotePic OSS，插件 ID 仍为 `notepic-oss`。在 Obsidian 桌面版 1.8.7 或更高版本中，打开「设置 → 第三方插件 → 浏览」，搜索 [NotePic](https://community.obsidian.md/plugins/notepic-oss)，安装并启用。点击左侧功能区的 **n** 图标即可打开图片面板。

排版、下载图片和检查附件引用都可以在本地完成，无需配置云存储。

### 只调整当前笔记中的一张图片

在「实时预览」模式下，将鼠标悬停在图片上，用工具栏调整尺寸。比如把宽度设为 480 像素，`![[map.png]]` 会变成 `![[map.png|480]]`。原图和其他笔记里引用这张图片的位置都不受影响。图片单独占一行时，还可以选择左对齐、居中或右对齐。

### 保存外链图片副本

在「当前笔记」中勾选外链图片，点击「下载」并选择目录。下载后，笔记仍然引用原网址。如果希望离线阅读时直接显示本地图片，需要把笔记中的链接改为本地路径。

### 整理改稿后留下的截图

打开「全部资产 → 未被引用」，按文件夹检查图片。删除前先确认这些图片是否还被库外的文章或其他应用使用，建议先备份。

### 发布文章时上传图片

在「设置 → NotePic」中连接自己的 S3 兼容存储，例如阿里云 OSS、腾讯云 COS 或 Cloudflare R2。打开「当前笔记 → 仅本地」，勾选要发布的图片，点击「上传」。插件会压缩、去重，并将上传成功的图片引用替换为公网链接。

> [!tip] 保留原图
> 上传前确认「同时删除本地文件」未勾选。面板会记住上次的选择。发布前可用未登录的浏览器检查图片链接能否访问。

更多配置示例见 [NotePic 中文帮助中心](https://luhuidev.com/NotePic/help/zh/)。

> [!info] 审核说明
> Obsidian 官方人员尚未对该插件进行人工审核。
