---
name: intl-skill-quality-checker
description: >
  Skill 质量检测工具。对已安装的 skills 进行自动化质量评估，按5个维度打分
  （问题-方案匹配度、完成度、容错性、Description精度、Token效率），输出评分报告和改进建议。
  触发词：检查skill质量、评估skill、skill质量报告、skill review、审查skill、
  check skill quality、evaluate skill、skill assessment。
---

# Skill 质量检测工具

自动评估已安装 skills 的质量，输出五维评分报告和可落地的改进建议。

## 固定流程

### 第 1 步：确定扫描目标

询问用户要扫描的范围：
- 单个 skill 目录（`--skill <dir>`）
- 批量扫描目录（`--scan-dir <dir>`）

如果用户已指定目标，跳过询问。

### 第 2 步：运行检测脚本

```bash
# 单个 skill
node {SKILL_DIR}/scripts/check_quality.mjs --skill <skill-dir>

# 批量扫描
node {SKILL_DIR}/scripts/check_quality.mjs --scan-dir <skills-dir>

# 输出到文件（可选）
node {SKILL_DIR}/scripts/check_quality.mjs --scan-dir <dir> --format json --output report.json
```

`{SKILL_DIR}` 替换为本 SKILL.md 所在目录的实际路径。

### 第 3 步：展示评分报告

将脚本输出以表格展示，包含：
- 五维分数（匹配/完成/容错/精度/效率，各 20 分，满分 100）
- 总分与评级（⭐⭐⭐⭐⭐ 90+ / ⭐⭐⭐⭐ 75-89 / ⭐⭐⭐ 60-74 / ⭐⭐ 40-59 / ⭐ <40）
- 每个维度的具体扣分原因
- 可落地的改进建议

### 第 4 步：按需提供改进方案

如果用户要求优化，参考 `references/scoring-criteria.md` 中的详细评分标准，给出具体修改建议。

## 评分维度概览

| 维度 | 分值 | 核心检查点 |
|------|------|-----------|
| 问题-方案匹配度 | 20 | 任务类型（执行/指导）与实现方案（脚本/纯Prompt）是否匹配 |
| 完成度 | 20 | 文件完整性、YAML frontmatter、无 TODO/FIXME |
| 容错性 | 20 | try/catch 覆盖率、fallback 机制、错误提示友好度 |
| Description 精度 | 20 | 触发词覆盖（中英文）、长度适中（50-300字符）、不泛化 |
| Token 效率 | 20 | SKILL.md 大小控制、渐进式披露、无重复内容 |

## 注意事项

- 脚本只用 Node.js 内置模块，零第三方依赖
- 评分为启发式静态分析，供参考，不替代人工审查
- 详细评分标准见 [references/scoring-criteria.md](references/scoring-criteria.md)
