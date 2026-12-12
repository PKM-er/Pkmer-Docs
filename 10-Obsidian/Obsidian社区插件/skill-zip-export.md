---
uid: 1796981885870005
title: "Obsidian 插件：Skill Zip Export"
tags: ["文件管理", "自动化与AI", "效率工具", "obsidian插件"]
description: "将笔记导出为 Claude 技能压缩包，其中 SKILL.md 由笔记属性和脚本、参考资料及资源子文件夹生成。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Skill Zip Export

> [!Note] 插件名片
> - 插件名称：Skill Zip Export
> - 插件作者：sevetech
> - 插件说明：将笔记导出为 Claude 技能压缩包，其中 SKILL.md 由笔记属性和脚本、参考资料及资源子文件夹生成。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sevehub/obsidian-skill-zip-export)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?skill-zip-export)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sevehub/obsidian-skill-zip-export/master/README.md)



## 概述

Skill Zip Export 将 Obsidian 笔记直接打包为 Claude 技能压缩包。它自动读取笔记属性中的名称和描述生成 SKILL.md 文件，并将笔记正文转化为技能指令。同时，插件会包含笔记同级目录下的 scripts、references 和 assets 子文件夹，形成符合 Claude 技能规范的标准目录结构，方便用户快速构建和分发 AI 技能包。

典型场景是开发自动化工作流或专用 AI 助手。例如，你编写了一个处理特定 API 请求的脚本，将其放在 scripts文件夹中，并在笔记正文里描述调用逻辑。运行导出命令后，插件会生成一个包含所有必要文件和说明的 zip 包。另一个场景是整理知识库，将参考文档存入 references 文件夹，配合笔记中的指引，让 Claude 能准确引用这些外部资料来回答问题。

相比手动打包，该插件的核心优势在于自动化目录结构生成。在配置的“技能文件夹”内新建笔记时，插件会自动创建对应的子文件夹结构，并随笔记重命名同步更新文件夹名，避免了手动维护目录的繁琐。此外，它支持将输出路径指定为库内文件夹或磁盘任意绝对路径，灵活适应不同的分发需求。

使用前需注意，该插件仅支持桌面版 Obsidian，移动端因无法执行子进程而不被支持。Linux 和 macOS 用户需确保系统安装了 zip 工具，Windows 则依赖 PowerShell。此外，笔记必须包含有效的 name 和 description 属性，且正文不能为空，否则导出会失败。如果你只需要导出纯文本笔记，或不需要打包复杂的脚本和资源文件，此插件可能过于复杂，不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


