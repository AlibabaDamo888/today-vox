---
name: vox
description: "Vox 风剪纸拼贴解说镜头：真实桌面、折叠纸质地图、黑白半调剪报带白剪边、黄/红毛线、粗标签条与高亮划过的衬线大标题，定格动画式移动。用户说「Vox 风格」时用。"
metadata:
  version: "today.1"
  today:
    category: video
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# vox（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：「做个 Vox 那种纸质拼贴风格的解释镜头」
- **用**：需要复古/纪录片感的 10 秒镜头
- **不用**：要实拍手工作品
- **不用**：长篇纪录片

## 怎么做

1. 给：一句核心结论、2–3 个支撑事实、一个要突出的数字。
2. 按 references 的 template 改文案与元素（地图、剪报、标签、毛线箭头）。
3. 交付 HTML 页或录屏（1080×1920 或 16:9）。

## 规则

- 剪报文字是装饰，不承载关键信息。
- 高亮只划一次、只划关键词。
