---
uid: 1796981848073008
title: "Obsidian 插件：Context Pack"
tags: ["自动化与AI", "文字处理", "效率工具", "obsidian插件"]
description: "将选定仓库中的笔记打包成一个适合大语言模型（LLM）处理的文本块，并附带 token 数量估算。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Context Pack

> [!Note] 插件名片
> - 插件名称：Context Pack
> - 插件作者：Atlas Creative
> - 插件说明：将选定仓库中的笔记打包成一个适合大语言模型（LLM）处理的文本块，并附带 token 数量估算。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bzucker4/context-pack)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?context-pack)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bzucker4/context-pack/master/README.md)



## 概述

Context Pack 旨在解决将 Obsidian 笔记库内容高效转化为大语言模型（LLM）可用上下文的问题。它允许用户将选定的笔记打包成单一的文本块，并提供基于字符数的 Token 估算，同时自动检测该文本是否超出你设定的特定模型上下文限制。通过一键生成或复制，你可以快速获得格式规范、结构清晰的提示词素材，无需手动整理笔记内容或计算长度。

典型场景包括整理项目文档或构建个人知识问答库。例如，当你需要让 AI 总结某个文件夹下的所有技术文档时，只需右键该文件夹选择“Copy as context pack”，即可将包含子文件夹的所有 Markdown 文件打包复制，并附带路径和 Frontmatter 信息。另一个场景是处理单篇笔记及其关联内容，通过“Pack current note and its links”命令，你可以立即获取当前笔记及其直接链接的所有笔记内容，方便向 AI 询问基于完整上下文的细节问题。

相比同类插件，Context Pack 的核心特色在于其“模型限制检查”功能。你可在设置中自定义常用模型的 Token 上限，插件会在生成时直接显示“通过”或“失败”的状态，帮助你避免输入超长文本导致的报错。此外，它支持 Markdown 和 XML 两种输出格式，并提供了精细化的选项，如是否保留 Frontmatter、文件路径，或自动剥离嵌入图片和链接，确保输入给 LLM 的内容干净且符合特定格式要求。

使用前需注意，其 Token 计数是基于“约 4 个字符等于 1个 Token”的快速估算，并非调用真实分词器，因此在接近模型上限时建议预留一定余量。该插件不适合需要精确 Token 计数、复杂嵌套链接深度遍历（仅支持深度 1）或处理非 Markdown 文件的需求。如果你的工作流主要依赖非文本媒体或需要多轮对话状态管理，此插件可能无法满足全部预期。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


