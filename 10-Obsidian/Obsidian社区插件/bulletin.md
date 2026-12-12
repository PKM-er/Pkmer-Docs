---
uid: 1796981846138001
title: "Obsidian 插件：Bulletin"
tags: ["第三方工具集成", "社交与社区", "效率工具", "obsidian插件"]
description: "把 Basecamp 里的消息板及其评论拉进你的仓库。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bulletin

> [!Note] 插件名片
> - 插件名称：Bulletin
> - 插件作者：chrisirving
> - 插件说明：把 Basecamp 里的消息板及其评论拉进你的仓库。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '社交与社区', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/schooltwistchris/obsidian-bulletin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bulletin)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/schooltwistchris/obsidian-bulletin/master/README.md)



## 概述

Bulletin 将 Basecamp 中的留言板及其评论同步至 Obsidian 库，实现项目沟通记录的本地化归档。它按项目结构生成笔记，将每条留言及其下的评论整合在同一文件中，评论以独立调用块呈现，清晰区分作者与时间。同时，插件自动转换 Basecamp 特有的格式为 Markdown，并保留指向原始内容的链接，方便在笔记中直接回溯上下文。

典型场景适用于需要长期留存团队沟通记录的用户。例如，你可以将某项目的关键决策留言拉取到本地，利用 Obsidian 的双向链接和搜索功能，快速关联相关文档或后续讨论。另一个例子是定期同步最新进展，在本地阅读时通过高亮和提及功能快速定位重点，无需频繁切换浏览器标签页。

相比其他同步工具，Bulletin 的核心特色是“绝不覆盖本地编辑”。一旦你修改了笔记内容或属性，插件在后续同步时会自动跳过该文件，确保个人笔记不被远程数据冲掉。此外，它通过指纹机制识别已同步笔记，即使移动文件或重装插件也不会产生重复项。插件仅具备只读权限，不会向 Basecamp 写入任何数据，且无遥测功能，数据直接从 Basecamp 流向本地库，隐私安全性较高。

使用前的主要限制是仅支持桌面端 Obsidian，移动端因登录机制限制暂不可用。同时，它仅读取 Basecamp 数据，无法在本地创建或修改 Basecamp 上的内容。如果你需要在 Basecamp 中直接编辑留言，或者希望实现双向实时同步，该插件并不适合。此外，每次连接仅对应一个 Basecamp 账号，切换账号需重新授权。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


