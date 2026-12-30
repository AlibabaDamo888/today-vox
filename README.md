# today-vox

```yaml
skill: vox
repo: https://github.com/AlibabaDamo888/today-vox
for: Today (todayai.cn) local skill
category: video
what: "Vox 风剪纸拼贴解说镜头：真实桌面、折叠纸质地图、黑白半调剪报带白剪边、黄/红毛线、粗标签条与高亮划过的衬线大标题，定格动画式移动。"
use_when:
  - "「做个 Vox 那种纸质拼贴风格的解释镜头」"
  - "需要复古/纪录片感的 10 秒镜头"
not_for:
  - "要实拍手工作品"
  - "长篇纪录片"
triggers:
  - "Vox 风格"
  - "剪纸拼贴动画"
  - "纸质拼贴解说"
skill_path: ~/.today/skills/user/vox/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-vox.git ~/.today/skills/user/vox
commands:
  - "读 references/upstream-skill.md 的完整流程（artemnovitckii/claude-animation-skills）"
input: "一句结论 + 2–3 个事实"
output: "Vox 风格动画页"
runtime: "纯提示词 + HTML 模板；上游 build.py 需 kit"
upstream: https://github.com/artemnovitckii/claude-animation-skills
upstream_stars: "4,229"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills)（2026-12-28：4,229 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-vox.git ~/.today/skills/user/vox
```

说「做一个 Vox 风格的 10 秒镜头：2024 年 AI 用电量相当于一个小国」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词；template.html 已附；build.py 需 kit 未实测。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/build.py
references/template.html
references/upstream-skill.md
references/world.json
```

## 致谢

- 上游：[artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills)

## 许可证

MIT，见 `LICENSE`。
