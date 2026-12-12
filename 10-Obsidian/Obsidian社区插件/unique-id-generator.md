---
uid: 1796981892232000
title: "Obsidian 插件：Unique ID Generator"
tags: ["编程与脚本", "模板与链接处理", "效率工具", "obsidian插件"]
description: "通过命令或 Templater 及其他脚本生成唯一 ID（base36、Sqids、NanoID、UUID、ULID、TypeID）。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Unique ID Generator

> [!Note] 插件名片
> - 插件名称：Unique ID Generator
> - 插件作者：cojiso
> - 插件说明：通过命令或 Templater 及其他脚本生成唯一 ID（base36、Sqids、NanoID、UUID、ULID、TypeID）。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编程与脚本', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/cojiso/obsidian-unique-id-generator)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?unique-id-generator)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/cojiso/obsidian-unique-id-generator/master/README.md)



## 概述

Unique ID Generator 旨在解决笔记中手动创建唯一标识符的繁琐问题，提供从短至 7 字符到128 位的多种 ID 生成能力。它支持 base36、Sqids、NanoID、UUID、ULID 和 TypeID 等格式，允许用户通过命令在光标处插入 ID 或将其复制到剪贴板。插件还具备灵活的脚本接口，可被 Templater 或其他自定义脚本调用，满足不同长度和排序需求的 ID 生成，极大提升了数据管理的自动化水平。

在典型场景下，若你需要为任务清单添加可排序的前缀，可利用其时间有序特性生成 ULID 或 UUID v7，确保按 ID 排序即按创建时间排序。例如，在 Templater 模板中直接调用 `api.typeid({ prefix: 'task' })`，即可在笔记元数据中自动生成带 `task_` 前缀的唯一 ID。此外，若只需快速为图表或附件添加简短标签，使用默认的 Sqids 格式生成 8 位无序 ID，既简短又避免了时间泄露风险，适合日常快速标记。

相比同类工具，该插件的核心优势在于对 ID 属性的精细控制与透明性。设置界面会实时展示当前格式对应的代码调用示例，方便用户理解底层逻辑。它明确区分了“本地唯一”、“抗碰撞”和“全局唯一”三种级别，并解释了不同格式在排序性（时间有序 vs 无序）和隐私性上的差异。这种对 ID 语义的清晰界定，帮助用户根据实际业务需求选择最合适的格式，而非盲目使用通用 UUID。

使用前需注意，时间基于的 ID（如 base36、Sqids、ULID）可被解码出创建时间，若需严格保密创建时刻，应选用 NanoID 或 UUID v4。此外，本地唯一格式在多设备同步时可能产生冲突，跨设备场景建议选用全局唯一格式。该插件不适合需要加密隐藏 ID 内容的场景，因为 Sqids 等格式仅混淆而非加密。若你的需求仅涉及简单的随机字符串生成且无需考虑排序或时间属性，原生 Obsidian 功能或更简单的脚本可能已足够，无需引入此插件的复杂性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


