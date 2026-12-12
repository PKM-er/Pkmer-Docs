---
uid: 1796981851641002
title: "Obsidian 插件：Ethiopian Calendar"
tags: ["日历与时间", "模板与链接处理", "自定义命令", "obsidian插件"]
description: "埃塞俄比亚日历视图、日期和时间命令，以及模板变量。——该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Ethiopian Calendar

> [!Note] 插件名片
> - 插件名称：Ethiopian Calendar
> - 插件作者：Ashenafi
> - 插件说明：埃塞俄比亚日历视图、日期和时间命令，以及模板变量。——该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['日历与时间', '模板与链接处理', '自定义命令', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ashenafidl/obsidian-ethiopian-calendar)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ethiopian-calendar)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ashenafidl/obsidian-ethiopian-calendar/master/README.md)



## 概述

Ethiopian Calendar 插件旨在将埃塞俄比亚历法深度融入 Obsidian 工作流。其核心功能包括通过斜杠命令快速插入当前的埃塞俄比亚日期或本地时间，提供基于模板变量的自动化替换功能，以及展示埃塞俄比亚历与公历并排的月度日历视图。它利用 Kenat 库进行精确的日期转换，确保所有 13 个月份（包括 Pagume）的计算准确无误，让用户无需手动换算即可在笔记中直接使用符合当地习惯的日期格式。

典型使用场景包括日常笔记记录和模板自动化。例如，你可以在日记模板中写入 `{{ethiopianDate}}`，当通过日历视图创建每日笔记时，插件会自动将其替换为所选日期的埃塞俄比亚日期，而非当前日期。另一个场景是快速插入时间戳，在笔记中输入 `/time` 即可插入当前本地时间，支持 24 小时制或带 Amharic 上午/下午标记的 12 小时制，方便记录事件发生的具体时刻。

相比同类插件，该插件的特色在于对多语言和本地化的深度支持。它允许用户选择英文、阿姆哈拉语或带有吉兹数字的阿姆哈拉语作为月份和星期名称，并提供多种日期和时间格式预设及自定义选项。此外，日历视图完全跟随 Obsidian 主题样式，包括浅色/深色模式、强调色和字体，且在窄屏设备上具有自适应布局。键盘导航支持 Tab、方向键、Page Up/Down 等快捷操作，提升了浏览效率。

使用前请注意，该插件依赖核心插件“Daily notes”或“Periodic notes”来创建每日笔记，若仅浏览日历可关闭“Open daily notes”设置。它不适合需要复杂历史日期批量转换或与其他非标准历法混合使用的场景。另外，模板变量替换仅处理以 `ethiopian` 开头的特定变量，未知或拼写错误的变量会被保留并触发警告，不会静默删除，确保数据安全性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


