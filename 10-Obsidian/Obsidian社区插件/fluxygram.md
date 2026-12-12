---
uid: 1796981852577000
title: "Obsidian 插件：Fluxygram"
tags: ["图表与可视化", "编程与脚本", "学习与教育", "obsidian插件"]
description: "会自己“讲故事”的动态图表：在 fluxygram 代码块里写好 JSON，就能看着它一步步动起来。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Fluxygram

> [!Note] 插件名片
> - 插件名称：Fluxygram
> - 插件作者：fluxygram
> - 插件说明：会自己“讲故事”的动态图表：在 fluxygram 代码块里写好 JSON，就能看着它一步步动起来。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '编程与脚本', '学习与教育', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fluxygram/fluxygram-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?fluxygram)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fluxygram/fluxygram-obsidian/master/README.md)



## 概述

Fluxygram 将静态的流程图转化为会“自我解释”的动态演示。你只需在笔记中编写一段 JSON 代码，图表就会按步骤自动播放：节点依次浮现，粒子沿连接线流动，镜头跟随故事推进。它支持阅读视图和实时预览，并自动适配 Obsidian 的明暗主题。若 JSON 格式有误，插件会直接提示需要修正的具体内容，无需调试代码即可快速修正。

典型场景如记录“密码重置”流程：先显示“忘记密码”节点，接着粒子流向“发送邮件”节点并展示对应说明，最后出现“设置新密码”。这种分步演示比传统静态图更直观，适合将复杂业务逻辑、系统架构或操作步骤拆解为可交互的叙事片段，帮助读者理解数据流向与状态变化。

相比其他绘图插件，Fluxygram 的核心优势在于“故事化”呈现。它允许通过 `steps` 字段控制每一步显示哪些节点、触发哪些连线动画及显示何种字幕，实现真正的分步讲解。此外，它提供在线可视化编辑器，可拖拽生成图表后复制 JSON 使用；也支持让 AI 直接生成符合格式的 JSON 代码，降低了创作门槛。

需注意，该插件完全在本地运行，不发起任何网络请求，隐私安全。但它不适合需要频繁手动编辑图表结构的场景，因为修改 JSON 不如图形化界面直观。若你只需要简单的静态连线图，或希望直接在笔记内拖拽调整节点位置，此插件可能并非最佳选择。它更适合那些希望将笔记中的流程说明升级为动态演示、且愿意接受 JSON 配置方式的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


