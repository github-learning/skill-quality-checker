# Skill 质量评分标准

本文档是 `check_quality.mjs` 的评分依据，也供人类审查者参考。
评分维度参照 Cursor/Codex 官方 Skill 编写规范设计。

## 总览

| 维度 | 分值 | 权重 |
|------|------|------|
| 问题-方案匹配度 | 0-20 | 20% |
| 完成度 | 0-20 | 20% |
| 容错性 | 0-20 | 20% |
| Description 精度 | 0-20 | 20% |
| Token 效率 | 0-20 | 20% |

满分 100，评级标准：
- ⭐⭐⭐⭐⭐ 优秀：90-100
- ⭐⭐⭐⭐ 良好：75-89
- ⭐⭐⭐ 合格：60-74
- ⭐⭐ 较差：40-59
- ⭐ 很差：0-39

---

## 1. 问题-方案匹配度（20分）

**核心思想**：skill 解决的问题类型决定实现方式。

> 官方依据：Codex skill-creator — "Set Appropriate Degrees of Freedom"；Cursor create-skill — "If Including Scripts: Scripts solve problems rather than punt"

### 任务类型判断

通过 description 中的关键词分类：
- **执行/操作类**（关键词：自动化、脚本、执行、运行、部署、扫描、生成、创建、API、fetch、build 等）→ 应有 scripts/
- **知识/指导类**（关键词：指南、规范、最佳实践、模板、流程说明等）→ 纯 Prompt 即可

### 评分规则

| 情况 | 分数 | 说明 |
|------|------|------|
| 有 scripts/ 且任务需要脚本 | 20 | 完美匹配 |
| 纯 Prompt 且任务只需指导 | 20 | 完美匹配 |
| 有 scripts/ 但任务不需要 | 14 | 过度工程化 |
| 无 scripts/ 但任务需要执行 | 8 | 方案不匹配 |

---

## 2. 完成度（20分）

**核心思想**：交付物是否完整、可用、符合规范。

> 官方依据：Codex — "SKILL.md (required): Contains name and description fields"；Codex — "Do NOT create extraneous documentation or auxiliary files: README.md, LICENSE, CHANGELOG.md, etc."

### 加分项

| 检查项 | 分值 | 判定方法 |
|--------|------|----------|
| SKILL.md 有 YAML 头（含 name + description） | 5 | 检查 frontmatter 中两个字段均存在且非空 |
| 脚本文件非空且可用 | 5 | scripts/ 下文件 > 10 字节 |
| 脚本有 shebang + 可执行权限 | 5 | 检查首行 `#!` 和 `mode & 0o111` |
| 有辅助目录（references/templates/examples） | 3-4 | 目录存在且非空 |

### 扣分项

| 项目 | 扣分 | 官方依据 |
|------|------|----------|
| 包含 TODO/FIXME/HACK/XXX | -2/个（最多-5） | 未完成标记意味着交付不完整 |
| 包含非必要文件（README.md、LICENSE、CHANGELOG.md 等） | -1/个（最多-3） | Codex 明确禁止 |
| name 字段不符合命名规范（非小写/含空格/超64字符） | -2 | Cursor 官方要求 |

### name 字段命名规范

> 官方依据：Cursor — "Max 64 chars, lowercase letters/numbers/hyphens only"；Codex — "Use lowercase letters, digits, and hyphens only"

- 最长 64 字符
- 仅允许小写字母、数字、连字符
- 优先使用动词开头的短语（如 `check-quality`、`sync-i18n`）

---

## 3. 容错性（20分）

**核心思想**：出错时能否优雅处理，而非直接崩溃。

> 官方依据：Cursor — "Error handling is explicit and helpful"

### 脚本类型检查

#### JavaScript/TypeScript
- `try { ... } catch` 块数量
- `.catch()` Promise 错误处理
- `finally` 清理逻辑
- 覆盖率 = 错误处理块数 / max(函数数, 1)

#### Python
- `try/except` 块数量 vs 函数数量
- `ImportError` 可选依赖处理

#### Shell
- `set -e` 或等效错误处理
- 关键命令后的 `if`/`||` 检查

### 覆盖率评分

| 覆盖率 | 分数 | 评价 |
|--------|------|------|
| ≥ 80% | 18-20 | 优秀 |
| 50-79% | 14-17 | 良好 |
| 30-49% | 10-13 | 一般 |
| 1-29% | 5-9 | 较低 |
| 0% | 3 | 无错误处理 |

### 纯 Prompt 型检查

检索容错关键词：「如果失败」「fallback」「降级」「备选」「出错时」「错误处理」「异常」「retry」「重试」「容错」「graceful」「recover」「恢复」

| 命中数 | 分数 |
|--------|------|
| ≥ 4 | 18 |
| 3 | 16 |
| 1-2 | 12 |
| 0 | 6 |

---

## 4. Description 精度（20分）

**核心思想**：description 是 skill 路由的唯一依据，必须精准。

> 官方依据：Cursor — "Description is critical for skill discovery"、"Include both WHAT and WHEN"、"Write in third person"；Codex — "description is the primary triggering mechanism"

### 加分项

| 检查项 | 分值 | 官方依据 |
|--------|------|----------|
| description 存在 | 5 | 必填字段 |
| 长度 50-300 字符 | 5 | 过短触发不到，过长浪费 token |
| 包含中文触发词 | 3 | 覆盖中文用户场景 |
| 包含英文触发词 | 3 | 覆盖英文用户场景 |
| 包含 WHAT + WHEN 结构 | 2 | Cursor 官方明确要求 |
| 使用第三人称（无"我""你"等） | 2 | Cursor 官方明确要求 |

### 扣分项

| 项目 | 扣分 |
|------|------|
| 包含泛化词（"所有""任何""任意""everything""anything"等） | -2/个（最多-5） |
| 太短（< 30字符） | 仅得1分 |
| 太长（> 500字符） | 仅得1分 |
| 使用第一/二人称（"我""你""I""you"） | -2 |

---

## 5. Token 效率（20分）

**核心思想**：SKILL.md 每次都会被完整加载，越精简越省 token。

> 官方依据：Cursor — "Keep SKILL.md Under 500 Lines"；Codex — "Keep SKILL.md body to the essentials and under 500 lines"、"Progressive Disclosure Design Principle"

### 文件大小评分

| SKILL.md 大小 | 基础分 |
|---------------|--------|
| < 2KB | 20 |
| 2-5KB | 15-19 |
| 5-8KB | 10-14 |
| 8-15KB | 5-9 |
| > 15KB | 0-4 |

### 行数检查

| 行数 | 影响 |
|------|------|
| ≤ 500 行 | 不扣分 |
| > 500 行 | -3 分（官方硬限制） |

### 加分项
- 有 references/templates/examples/docs 等外部文件（渐进式披露）→ +3（上限20）

### 扣分项
- SKILL.md 中有 3+ 行重复内容 → -3
- SKILL.md 超过 500 行 → -3
