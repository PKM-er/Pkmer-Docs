---
uid: 1796981880246004
title: "Obsidian 插件：R2 Post-Quantum Sync"
tags: ["安全与隐私", "备份与恢复", "第三方工具集成", "obsidian插件"]
description: "基于后量子加密技术（ML-KEM-1024 和 AES-256-GCM），实现与 Cloudflare R2 的双向仓库同步。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：R2 Post-Quantum Sync

> [!Note] 插件名片
> - 插件名称：R2 Post-Quantum Sync
> - 插件作者：gabrielbraz827
> - 插件说明：基于后量子加密技术（ML-KEM-1024 和 AES-256-GCM），实现与 Cloudflare R2 的双向仓库同步。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['安全与隐私', '备份与恢复', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gabrielbraz827/r2-pqc-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cloudflare-pqc-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gabrielbraz827/r2-pqc-sync/master/README.md)



## 概述

R2 Post-Quantum Sync 是一款专为 Obsidian 设计的云同步插件，它利用后量子加密技术实现本地库与 Cloudflare R2 存储之间的双向同步。其核心在于采用 NIST 标准化的 ML-KEM-1024 密钥封装机制，结合 AES-256-GCM 对称加密，确保数据在传输和存储过程中的极高安全性。不同于传统同步方案，该插件在本地完成所有加密操作，仅将加密后的密文上传至云端，从而有效抵御未来量子计算机可能带来的解密威胁，保护长期保存的敏感笔记。

典型使用场景包括个人长期知识管理或多设备间的安全同步。例如，一位研究人员需要在工作电脑和移动设备上无缝访问包含未发表研究草稿的笔记库，同时担心云端数据泄露；或者一位用户希望将包含医疗记录和个人日记的 Vault 备份到云端，且要求即使云服务商被攻破，数据内容也无法被读取。通过该插件，用户只需在设备间输入相同的加密口令，即可实现跨平台的安全同步，无需依赖第三方同步服务器。

相比同类插件，R2 Post-Quantum Sync 的最大特色是实现了真正的“零知识”云存储。它不仅加密文件内容，还通过 HMAC-SHA256 对文件路径进行混淆，并加密远程索引文件，使得 Cloudflare R2 只能看到无意义的哈希值和密文，无法获知笔记标题、文件夹结构等元数据。此外，它支持三向冲突检测，提供“保留两者”、“最新修改优先”等多种冲突解决策略，并具备防篡改机制，任何对云端文件的微小改动都会在解密时立即被识别并拒绝。

使用前需注意，该插件要求用户拥有 Cloudflare 账户并配置 R2 存储桶及 API 令牌，且加密口令一旦丢失无法找回，必须妥善保存在密码管理器中。它不适合那些对实时同步延迟极度敏感、或不愿配置云存储凭证的用户。由于加密过程涉及复杂的后量子算法计算，在低性能设备上首次同步或大量文件上传时，可能会比传统同步插件消耗更多的 CPU 资源和时间。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


