---
uid: 1796981852281004
title: "Obsidian 插件：file-crypt"
tags: ["安全与隐私", "文件管理", "效率工具", "obsidian插件"]
description: "一款用于加密笔记和画布的简单插件。- 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：file-crypt

> [!Note] 插件名片
> - 插件名称：file-crypt
> - 插件作者：addict
> - 插件说明：一款用于加密笔记和画布的简单插件。- 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['安全与隐私', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/addicat/Obsidian-File-crypt-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?file-crypt)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/addicat/Obsidian-File-crypt-plugin/master/README.md)



## 概述

File-crypt 旨在解决笔记内容在磁盘上的明文存储风险，核心功能是对笔记和画布文件进行透明加密。它采用 AES-256-GCM 算法，在文件写入磁盘前自动加密，读取时实时解密，确保明文数据永不落盘。对于用户而言，操作体验与普通文件无异，打开、编辑和保存过程完全透明，无需手动转换格式或记忆复杂的加密流程。

典型使用场景包括保护敏感的个人日记或工作机密。例如，你可以右键点击包含财务数据的 Markdown 笔记或复杂的 Excalidraw 画布，选择“保护”并设置主密码。之后，这些文件在磁盘上仅显示为乱码，但在 Obsidian 解锁状态下可正常查看和编辑。若需临时离开，点击锁形图标即可锁定库，所有受保护文件的标签页会关闭且无法被读取，有效防止旁人窥视。

相比同类插件，File-crypt 的一大特色是零依赖且无网络请求，完全基于内置 Web Crypto API，隐私安全性极高。它支持对 `.md`、`.canvas` 和 `.excalidraw` 文件进行拦截加密，并具备自动锁定功能，如窗口失去焦点或闲置超时后自动上锁。此外，加密前的压缩机制通常使加密后的文件体积小于原始明文文件，在保障安全的同时优化了存储效率。

使用前需注意，主密码一旦遗忘无法找回，请务必牢记。若担心隐私泄露，建议禁用 Obsidian 内置的“文件恢复”插件，因其快照以明文形式存储在库外。同时，若启用“索引受保护笔记”选项，链接和标签会存入本地缓存，需根据需求权衡是否开启。此插件目前仅在桌面端测试，移动端和 Obsidian Sync 未经验证，且卸载前必须执行“解密所有文件”操作，否则文件将永久无法读取。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


