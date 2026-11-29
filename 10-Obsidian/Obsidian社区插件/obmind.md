---
uid: 1786577080646000
title: 'MindBraid，Obsidian 上你能找到的最好的思维导图插件！'
tags: ['思维导图', '图表与可视化', '编辑工具', '效率工具', 'obsidian插件']
description: '用 MindBraid 把当前 Markdown 笔记变成可编辑的思维导图，在节点旁阅读关联正文，并从导图创建演示文稿。'
author: Soren-ac
type: practice
draft: false
editable: true
modified: 20261129144029
---

# MindBraid，Obsidian 上你能找到的最好的思维导图插件！

> [!Note] 插件名片
> - 插件名称：MindBraid
> - 插件作者：Soren-ac
> - 插件 ID：`obmind`
> - 本文对应版本：`0.1.5`
> - 插件说明：将 Obsidian 中的当前 Markdown 笔记转换为可编辑的思维导图，并支持节点正文和演示文稿。
> - 使用环境：桌面版 Obsidian `1.7.2` 或更新版本
> - 官方安装：[Obsidian 社区插件页](https://community.obsidian.md/plugins/obmind)
> - 项目地址：[Soren-ac/MindBraid](https://github.com/Soren-ac/MindBraid)

我是 MindBraid 的开发者。我做这个插件，是因为整理项目笔记时经常需要在两种视角之间切换。写访谈记录时，我想保留完整的上下文；梳理方案时，我想一眼看清问题、证据和下一步。MindBraid 用当前笔记的标题和嵌套列表生成导图，允许我直接在图里调整这些结构。

![[mindbraid-0.1.5-overview.png]]

## 用一份项目笔记试试

在桌面版 Obsidian 中打开「设置 → 第三方插件 → 浏览」，搜索 **MindBraid**，安装后启用。也可以从 [0.1.5 发布页](https://github.com/Soren-ac/MindBraid/releases/tag/0.1.5)下载 `main.js`、`manifest.json` 和 `styles.css`，将它们放入目标库的 `.obsidian/plugins/obmind/` 后重新加载 Obsidian。

新建一份名为「产品调研」的笔记，粘贴以下内容：

```markdown
## 访谈发现

三位新人都卡在第一步。他们看得懂功能说明，但不知道应该先做什么。

> [!tip] 访谈结论
> 先给一个可以立刻完成的小任务。

- [x] 整理访谈记录
- [ ] 对比两种引导流程
  - 记录完成第一步的时间
  - 标出犹豫和退出的位置

## 下一步

- 画出第一屏的两个版本
- 约两位新用户复测
```

打开命令面板，执行「为当前笔记打开思维导图」。笔记名成为中心节点，标题和列表成为主题。双击节点可以编辑，`Tab` 新建子主题，`Enter` 新建同级主题。拖动分支时可以先看目标预览，再松手提交。试着把「约两位新用户复测」拖到「对比两种引导流程」下面，然后回到原笔记查看结构变化。

点击「访谈发现」节点旁的正文图标，就能查看关联段落和提示块。受支持的引用、围栏代码也可以这样阅读。浮窗里的「在 Markdown 源码中定位」适合需要修改正文时使用。

![[mindbraid-0.1.5-topic-notes.png]]

## 用同一张图讲一次方案

临时讲解时，点击工具栏的播放按钮，先看总览，再沿分支浏览或逐步展开主题。源笔记没有变化时，退出会恢复之前的选中、折叠和视口状态。

需要反复讲解时，打开侧栏的「演示」，创建一份演示文稿。我会把总览放在第一页，再把「访谈发现」和「下一步」分别加入后续页面。给「访谈发现」加一段演讲备注，并选择按子节点逐步揭示，就能在讲到证据时再展开相应的任务。

![[mindbraid-0.1.5-deck.png]]

播放时可使用演讲者视图查看当前页、下一页和计时器，也可以开启聚光灯。演示文稿保存在插件数据中，播放和导出都不会改写源笔记。已保存的演示可导出为 PDF 或 PNG/JPEG 图片序列，在支持的环境中也可导出 WebM。

![[mindbraid-0.1.5-presenter.png]]

## 调整外观与画布操作

`0.1.5` 内置 13 种样式和 14 套配色，可分别选择布局、节点样式和颜色。鼠标滚轮和触控板双指滑动用于平移，捏合或按住 `Ctrl` / `Cmd` 滚动用于缩放。

MindBraid 只读取当前导图对应的笔记，插件在本地运行。节点编辑、创建和结构拖放等显式操作会修改源笔记。

更多界面截图见 [中文产品页](https://soren-ac.github.io/MindBraid/)。如果你在自己的笔记里遇到无法呈现的结构，欢迎在 [GitHub Issues](https://github.com/Soren-ac/MindBraid/issues) 附上可以复现的 Markdown 片段。
