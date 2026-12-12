---
uid: 1796981865771000
title: "Obsidian 插件：Meme Shortcodes"
tags: ["图片与PDF", "编辑工具", "样式与美化", "obsidian插件"]
description: "用 :shortcodes 和可视化选择器，轻松插入自定义表情包和反应图。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Meme Shortcodes

> [!Note] 插件名片
> - 插件名称：Meme Shortcodes
> - 插件作者：noah-tran
> - 插件说明：用 :shortcodes 和可视化选择器，轻松插入自定义表情包和反应图。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图片与PDF', '编辑工具', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/noah-tran/meme-shortcodes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?meme-shortcodes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/noah-tran/meme-shortcodes/master/README.md)



## 概述

Meme Shortcodes 旨在解决在笔记中插入自定义表情包、贴纸或反应图片的繁琐问题。它允许用户通过输入简短的 `:shortcode` 触发词、使用可视化选择器或自定义快捷键，快速将本地图片库中的内容插入到 Markdown 笔记中。该插件完全基于本地优先原则，所有图片均存储在 Obsidian 库内（默认 `_memes/` 文件夹），不依赖网络请求，也不包含任何版权图片，确保隐私安全且离线可用。

在日常写作或聊天式笔记中，你可以直接输入 `:do` 唤起模糊搜索弹窗，快速选中并插入表情包；或者输入 `:doge:` 后，若匹配唯一，插件会立即自动展开图片。此外，通过添加 `|SIZE` 参数（如 `:doge|32:`），你可以灵活调整单次插入的图片宽度，使其完美适配行内文本或段落排版，无需手动修改嵌入代码。

相比其他依赖网络或固定图片集的插件，Meme Shortcodes 的核心特色在于其强大的离线管理与个性化能力。它支持通过拖拽、剪贴板粘贴或导入 `.zip` 包来构建个人图片库，并提供了离线 Canvas 编辑器，允许用户直接在库中为图片添加上下文字生成新表情包。此外，插件具备智能触发规则，能自动忽略时间戳、URL 和代码块中的冒号，避免误触，并支持将常用表情设为“收藏夹”，从而动态注册专属快捷键，实现一键插入。

使用前需注意，该插件要求 Obsidian 版本不低于 1.7.2，且图片文件必须预先放置在库内指定文件夹中，它不会自动从互联网下载图片。因此，如果你希望使用网络上流行的实时表情包，或者需要插件自动同步云端图片库，此插件并不适合。它更适合那些拥有本地图片资源、注重数据隐私，并希望在笔记中高效管理自定义视觉元素的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


