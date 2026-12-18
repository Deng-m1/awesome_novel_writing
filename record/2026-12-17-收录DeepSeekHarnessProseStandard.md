# 2026-12-17 收录 DeepSeek Harness Prose Standard

- 来源：<https://x.com/bei351009016/status/2133252214999093594>
- 项目：<https://github.com/deepseek-ai/deepseek-harness>
- 入口：`.agents/skills/dsh-prose-standard/SKILL.md`
- 分类：`revision`（文风修订、去模板化与质量检查），`scope: adjacent`
- 证据提交：`d87fa15ef2c744cab21b4684eb7bd3d882c36a39`
- 许可：MIT（Copyright 2026 DeepSeek）

## 核验结论

帖子把它描述成 DeepSeek 官方用来治「写作 AI 味」的通用写作 Skill，但仓库原文的实际定位是 **deepseek-harness 仓库内部的 prose standard**：

- 适用对象是仓库文档、JSDoc/代码注释、测试说明、README、Agent Notes、Prompt、诊断信息与 CLI/UI 文案，不针对小说正文、中文散文或个人表达习惯。
- 要求显式 `scope`，缺省直接停止；默认排除 `vendor/` 与归档 Agent Notes；绑定该仓库的 `AGENTS.md`、文档路径与验证脚本。
- 核心编辑规则是保留每个事实命题/契约，删推理过程、重复和装饰；自述为 guidance, not a script/checklist，不提供自动检测器。
- 帖子建议把规范交给 Agent 提炼成用户自己的去 AI 味 Skill，属于用户的二次改编提示，不是仓库官方功能，效果未验证。

仍按合集对通用写作工具的相邻口径收入 `revision`，明确为仓库级技术写作规范，不把它写成小说去 AI 味或通用中文润色工具。

## 校验

- `python scripts/refresh_metrics.py`
- `python scripts/build.py`
- `python -m unittest discover -s tests -v`
- `python scripts/build.py --check`
