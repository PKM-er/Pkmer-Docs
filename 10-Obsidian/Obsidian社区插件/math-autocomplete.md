---
uid: 1796981864942000
title: "Obsidian 插件：Math Autocomplete"
tags: ["编辑工具", "学术与科研", "学习与教育", "obsidian插件"]
description: "在数学公式中提供 LaTeX 自动补全，并显示渲染后的预览效果；补全建议会根据你笔记中的使用频率进行排序。此外，还内置了证明题和问答题模板，支持用 Tab 键快速填充占位符，并附带解题思路。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Math Autocomplete

> [!Note] 插件名片
> - 插件名称：Math Autocomplete
> - 插件作者：emillaursen2004
> - 插件说明：在数学公式中提供 LaTeX 自动补全，并显示渲染后的预览效果；补全建议会根据你笔记中的使用频率进行排序。此外，还内置了证明题和问答题模板，支持用 Tab 键快速填充占位符，并附带解题思路。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编辑工具', '学术与科研', '学习与教育', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/emil513t/obsidian-math-autocomplete)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?math-autocomplete)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/emil513t/obsidian-math-autocomplete/master/README.md)



## 概述

Math Autocomplete 专为数学笔记写作设计，核心功能是提供基于个人笔记习惯的 LaTeX 自动补全，并支持定义笔记变量。它不仅能快速插入公式，还能直接计算 Hessian 矩阵、逆矩阵、高斯消元等数学对象，并自动生成包含每一步推导过程的完整解题方案，让复杂的数学推导变得直观且可追溯。

典型场景如学习优化理论时，你只需在笔记中定义函数 f 和矩阵 A，输入 \hessian 即可得到针对该函数的二阶导数矩阵及详细计算步骤；若需证明矩阵正定性，输入 \posdef 并选择带星号的推荐路径，插件会自动代入你的变量值，生成包含对称化简和特征值分析的完整证明文本，无需手动填写繁琐的中间步骤。

相比同类插件，其最大特色在于“离线精确计算”与“笔记变量联动”。它不依赖 AI 或网络，所有计算由内置代数引擎完成，确保结果准确。此外，它能学习你常用的 LaTeX 命令并优先展示，且支持从笔记中自动提取变量，甚至能根据变量值动态生成反例证明（如指出矩阵非正定的具体向量），这种动态适配能力在同类工具中较为罕见。

使用前需注意，Python 代码片段功能需本地安装 sympy 和 numpy 环境才能运行。该插件不适合需要即时网络搜索或依赖 AI 生成非标准数学内容的用户，也不适合仅进行简单文本记录、无需复杂公式推导或变量联动的轻量级笔记需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


