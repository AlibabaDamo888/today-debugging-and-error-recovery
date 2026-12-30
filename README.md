# today-debugging-and-error-recovery

```yaml
skill: debugging-and-error-recovery
repo: https://github.com/AlibabaDamo888/today-debugging-and-error-recovery
for: Today (todayai.cn) local skill
category: coding
what: "系统化找根因的调试流程：先止损保现场，再分诊、复现、缩小范围、验证修复，不靠猜。"
use_when:
  - "测试红了、构建挂了、昨天还好好的"
  - "报错看不懂，想按流程查"
  - "线上出问题要一边止损一边找原因"
not_for:
  - "直接改代码试运气"
  - "代码评审（用 code-review-and-quality）"
triggers:
  - "这个报错怎么回事"
  - "昨天还好好的今天坏了"
  - "帮我 debug"
  - "测试挂了帮我看看"
skill_path: ~/.today/skills/user/debugging-and-error-recovery/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-debugging-and-error-recovery.git ~/.today/skills/user/debugging-and-error-recovery
commands:
  - "读 references/upstream-skill.md 的完整流程（addyosmani/agent-skills）"
input: "报错文本、日志或可复现步骤"
output: "根因一句话 + 修复 + 复验结果"
runtime: "纯提示词；可跑命令复现"
upstream: https://github.com/addyosmani/agent-skills
upstream_stars: "127125"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)（2026-12-28：127125 ★ · MIT · 最近更新 2026-12-23）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-debugging-and-error-recovery.git ~/.today/skills/user/debugging-and-error-recovery
```

把报错原文贴给它，说「按流程查根因」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
references/shared/agent-first-clis.md
```

## 致谢

- 上游：[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

## 许可证

MIT，见 `LICENSE`。
