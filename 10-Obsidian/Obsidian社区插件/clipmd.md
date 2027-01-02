---
uid: 1791709366067000
title: Obsidian 插件：Clip2MD 网页、公众号、小红书与播客剪藏同步
tags: ['剪藏', '网页剪藏', '公众号', '小红书', '播客转文字', 'obsidian插件']
description: 将微信公众号、小红书、抖音、B站、知乎、小宇宙播客与网页剪藏为纯净 Markdown 与 AI 笔记，并自动同步图片与博主订阅至本地 Obsidian 知识库
author: clip2md
type: other
draft: false
editable: true
modified: 20270102115500
---

# Obsidian 插件：Clip2MD

> [!Note] 插件名片
> - 插件名称：Clip2MD（插件 ID：`clipmd`）
> - 插件作者：clip2md
> - 插件说明：将微信公众号、小红书、抖音、B站、知乎、小宇宙播客与公开网页剪藏为纯净 Markdown 与结构化 AI 笔记，支持本地图片下载、星标/标签两层漏斗过滤及博主订阅归档，桌面与移动端均可用（`isDesktopOnly: false`）。
> - 插件分类：`['剪藏', '网页剪藏', '公众号', '小红书', '播客转文字', 'obsidian插件']`
> - 项目地址：[点我访问](https://github.com/clip2md/clip2md-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?clipmd)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/clip2md/clip2md-plugin/main/README.md)
> - 官方网站：[https://clip2.md](https://clip2.md)

## 概述与解决痛点

日常在手机微信、小红书、B站或小宇宙播客中看到有价值的内容时，传统网页剪藏往往面临三大痛点：

1. **多端采集割裂与防盗链失效**：手机端不方便开电脑浏览器扩展，且公众号、小红书外链图片过一段时间容易裂图。
2. **音视频与播客缺乏文字沉淀**：B 站长访谈、抖音干货、小宇宙与 Apple 播客无法直接变成可全文检索的 Markdown 笔记。
3. **不加筛选直灌知识库导致吃灰**：所有随手收藏一股脑塞进 Vault，很快把个人知识库变成低信噪比“电子垃圾场”。

**Clip2MD** 采用 **「多端随手采集 → 云端清洗/转写与两层过滤 → 本地纯净 Markdown + 图片自动落库」** 的工作流，且插件坚持 **MIT 开源、零客户端遥测（0 Telemetry）、仅访问当前 Vault 目录**。

## 核心特性

- **桌面与移动端全平台同步（`isDesktopOnly: false`）**：通过微信扫码或 API Key 绑定设备，支持手动同步、启动自动同步与定时同步。
- **两层漏斗防垃圾库（按星标 / 多级标签过滤）**：支持设置“仅同步标星任务”或按包含/排除标签过滤当前 Vault 的同步范围，把“随手稍后读”与“永久知识库”干净分离。
- **图片自动本地化**：自动将剪藏文章中的图片下载到 Vault 指定附件目录，并改写为本地相对链接，彻底告别防盗链失效。
- **高自由度 YAML 与正文模板**：自定义保存目录、文件名、YAML Frontmatter 属性及正文展示顺序（可选 `智能笔记 → 原文`、`原文 → 智能笔记`、`仅智能笔记` 或 `仅原文`），支持实时预览及可选剥离标题 `#话题` 写入 YAML `tags`。
- **本地编辑冲突保护**：重复同步时自动检测用户对本地 Markdown 文件的修改，提供并排对比、保留本地编辑或先备份至 `.clip2md-note-backups` 再更新的安全保护。

## 快速上手（3 步闭环）

1. **安装并绑定账号**：在 Obsidian 社区插件市场（或 GitHub Release 下载 `main.js`、`manifest.json`、`styles.css` 放入 `.obsidian/plugins/clipmd/`）启用 **Clip2MD**，在插件设置页微信扫码完成绑定。
2. **配置目录与两层过滤规则**：设置目标文件夹（如 `Clippings/`）、本地图片保存目录（如 `Clippings/assets/`），推荐开启「按星标或指定标签过滤同步」。
3. **多端随手采集，打开 Obsidian 自动入库**：
   - **手机端**：微信关注「Clip2MD」服务号或添加企业微信剪藏助手，把公众号文章、小红书/抖音/B站/小宇宙分享链接直接转发过去（支持顺手附带 `#标签` 秒分类）；
   - **电脑端**：使用 Clip2MD 浏览器扩展一键剪藏、框选片段，或在小红书/抖音/B站收藏夹列表页批量优选导入；
   - 打开 Obsidian 点击「立即同步」（或开启启动自动同步），纯净 Markdown 与本地图片即刻归档到位。

## 推荐 YAML 模板参考

```yaml
---
title: "{{title}}"
source: "{{source_url}}"
platform: "{{platform}}"
author: "{{author}}"
clipped_at: "{{created_at}}"
tags: {{tags}}
---
```

## 费用与隐私说明

- 插件本身免费开源（MIT），无任何客户端遥测与广告；云端剪藏与音视频转写需连接 Clip2MD 账号（免费账号享有每日免费基础剪藏额度，亦支持小程序激励视频免费补额及按需付费套餐）。
- 全渠道统一为单一纯云端同步插件（无自更新器、无外部二进制下载，所有同步文件严格限定在当前 Vault 内）；详细的远程服务域名用途与服务端数据处理说明请参阅项目 [README](https://github.com/clip2md/clip2md-plugin#readme) 与 [隐私政策](https://clip2.md/privacy)。
