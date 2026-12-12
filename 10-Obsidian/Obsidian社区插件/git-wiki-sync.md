---
uid: 1796981853417000
title: "Obsidian 插件：Git Wiki Integration"
tags: ["第三方工具集成", "文件管理", "效率工具", "obsidian插件"]
description: "直接在仓库里同步和管理 GitLab 和 GitHub 的 Wiki。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Git Wiki Integration

> [!Note] 插件名片
> - 插件名称：Git Wiki Integration
> - 插件作者：Grzegorz Sierocki
> - 插件说明：直接在仓库里同步和管理 GitLab 和 GitHub 的 Wiki。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/grzeskobyte/obsidian-gitlab-wiki-integration)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?git-wiki-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/grzeskobyte/obsidian-gitlab-wiki-integration/master/README.md)



## 概述

Git Wiki Integration 将 GitLab 或 GitHub 的 Wiki 直接同步到你的 Obsidian 库中，让你无需切换浏览器即可在本地编辑远程文档。插件会将 Wiki 内容克隆到库内的特定文件夹，并在文件资源管理器中显示每个文件的修改状态，如已修改、已创建或已删除。通过一键同步功能，你可以提交本地更改、拉取服务器最新版本并推送更新，整个过程在本地完成，确保文档管理与日常笔记工作流无缝衔接。

典型场景包括团队技术文档维护或个人知识库同步。例如，当你在 GitHub 仓库中维护 API 文档时，可以直接在 Obsidian 中修改 Markdown 文件，点击同步按钮即可将更改推送至 GitHub，无需手动打开网页或复制粘贴。另一个例子是，如果你使用 GitLab 管理内部项目 Wiki，可以在本地离线编辑后，待网络恢复时一键同步，既保留了 Obsidian 的编辑体验，又确保了文档的集中存储。

相比其他 Git 插件，该工具专注于 Wiki 管理，自动处理克隆路径隔离，避免与主库文件混淆。它通过调用本地 Git 程序执行操作，不直接读取或存储你的凭据，而是依赖你电脑上的 Git 配置和 SSH 密钥，提高了安全性。此外，插件在发生冲突时会保留本地提交而不强制推送，防止数据丢失，这种保守策略对于重要文档管理尤为友好。

使用前需确保电脑已安装 Git 并配置好凭据，且拥有对目标仓库的写入权限。该插件不适合需要频繁处理大量非 Wiki 代码文件的场景，因为它主要面向文档同步。另外，若你习惯在 URL 中直接嵌入 Token，请注意新版已禁止此做法，必须使用 SSH 或 Git 凭据助手，旧版用户需迁移配置并撤销旧 Token。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


