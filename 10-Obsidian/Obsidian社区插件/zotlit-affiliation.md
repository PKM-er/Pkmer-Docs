---
uid: 1796981862106001
title: "Obsidian 插件：Literature Affiliation"
tags: ["学术与科研", "自动化与AI", "效率工具", "obsidian插件"]
description: "创建文献笔记时，根据论文的 DOI 自动补全最后一位作者的所属机构和所在国家。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Literature Affiliation

> [!Note] 插件名片
> - 插件名称：Literature Affiliation
> - 插件作者：jack
> - 插件说明：创建文献笔记时，根据论文的 DOI 自动补全最后一位作者的所属机构和所在国家。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['学术与科研', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jiaze-li/obsidian-literature-affiliation)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?zotlit-affiliation)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jiaze-li/obsidian-literature-affiliation/master/README.md)



## 概述

Literature Affiliation 旨在解决文献笔记中通讯作者单位信息缺失的痛点。它通过读取笔记中的 DOI 和最后一位作者姓名，调用 OpenAlex 数据库自动查询并填充该作者所属机构及国家信息。插件独立运行，无需安装 ZotLit、配置 API 密钥或依赖 Python/Node.js 环境，也不进行后台轮询，只需笔记包含 `DOI` 和 `last_author` 两个属性即可工作。

典型场景是当你从 Zotero 等工具导入文献时，笔记已具备 DOI 和作者信息，插件会在元数据生成后自动完成单位填充。例如，新建一篇关于新加坡国立大学研究的论文笔记，插件会自动识别最后一位作者，并在 frontmatter 中写入“National University of Singapore, Singapore”。若自动填充未触发，你也可通过命令面板手动执行“Fill affiliation for current literature note”来补全现有笔记。

相比其他依赖复杂脚本或外部服务的插件，其特色在于轻量且隐私友好。仅向 OpenAlex 发送标准化 DOI，作者姓名在本地比对，不上传笔记正文或库内其他内容，无遥测数据。插件会保守处理名称匹配，若名称差异较大或缺失 DOI，它会安全跳过而非猜测，避免错误覆盖已有数据。

需要注意的是，OpenAlex 的数据覆盖率和政策可能变化，且机构信息反映的是论文发表时的署名单位，未必是作者当前就职地。最后一位作者也不等同于通讯作者。此外，插件不会自动重试失败查询，新笔记的元数据观察窗口仅为 60 秒，若后续修改了 DOI 或作者信息，需手动触发命令。对于不需要自动填充单位，或依赖非 DOI 来源文献的用户，此插件可能不适用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


