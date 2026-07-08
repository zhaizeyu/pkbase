# Agent-Native Markdown Knowledge Base 安装说明

本说明用于初始化一个个人知识库模板。知识库不绑定具体 Agent，也不绑定 Obsidian、VitePress、Docsify 等展示层。

## 1. 执行前确认

先询问用户目标目录：

```text
请提供要初始化知识库的目录路径。

示例：
/data/obsidian/vaults/main

也可以输入：
.
表示当前目录。
```

将用户提供的路径记为 `REPO_DIR`。

执行规则：

- 不擅自选择默认目录。
- 目录不存在时，询问用户是否创建。
- 不删除已有文件。
- 覆盖已有文件前，先备份为：`原文件名.bak-YYYYMMDD-HHMMSS`。
- 不自动 `git push`。
- 未经确认，不自动 commit。

## 2. 创建目录

```bash
cd "$REPO_DIR" || exit 1
git rev-parse --is-inside-work-tree >/dev/null 2>&1 || git init

mkdir -p \
  00-inbox \
  10-sources/articles \
  10-sources/links \
  10-sources/papers \
  10-sources/books \
  10-sources/notes \
  10-sources/screenshots \
  10-sources/images \
  10-sources/pdfs \
  10-sources/audio \
  10-sources/video \
  10-sources/code \
  10-sources/chats \
  10-sources/assets \
  10-sources/metadata \
  20-wiki/concepts \
  20-wiki/entities \
  20-wiki/projects \
  20-wiki/areas \
  20-wiki/questions \
  20-wiki/syntheses \
  20-wiki/contradictions \
  20-wiki/sources \
  20-wiki/skills \
  30-memory \
  40-agent/reports \
  40-agent/logs \
  40-agent/handoffs \
  40-agent/prompts \
  50-outputs/blogs \
  50-outputs/xiaohongshu \
  50-outputs/prd \
  50-outputs/slides \
  50-outputs/scripts \
  50-outputs/tutorials \
  50-outputs/readme \
  .agents/skills/inbox-triage \
  .agents/skills/wiki-ingest \
  .agents/skills/wiki-query \
  .agents/skills/wiki-lint \
  .agents/skills/wiki-publish \
  .agents/skills/memory-maintenance
```

## 3. 目录职责

- `00-inbox/`：临时入口。
- `10-sources/`：原始资料。
- `20-wiki/`：结构化知识。
- `30-memory/`：长期记忆。
- `40-agent/`：任务报告、交接、临时记录。
- `50-outputs/`：对外输出。
- `.agents/skills/`：可迁移 Skill。

## 4. 核心文件

需要创建：

```text
AGENTS.md
README.md
20-wiki/index.md
20-wiki/log.md
20-wiki/home.md
30-memory/index.md
30-memory/profile.md
30-memory/preferences.md
30-memory/project-state.md
30-memory/architecture.md
30-memory/decisions.md
30-memory/workflows.md
30-memory/pitfalls.md
30-memory/constraints.md
30-memory/open-questions.md
30-memory/prompts.md
30-memory/tools.md
30-memory/environments.md
30-memory/evaluation.md
30-memory/deprecated.md
40-agent/tasks.md
40-agent/inbox.md
.agents/skills/inbox-triage/SKILL.md
.agents/skills/wiki-ingest/SKILL.md
.agents/skills/wiki-query/SKILL.md
.agents/skills/wiki-lint/SKILL.md
.agents/skills/wiki-publish/SKILL.md
.agents/skills/memory-maintenance/SKILL.md
```

不要在 `00-inbox/` 或 `10-sources/` 创建虚假示例资料。

## 5. AGENTS.md 模板

```md
# AGENTS.md

你正在维护一个通用的 Agent-Native Markdown 第二大脑知识库。

这个知识库不绑定任何单一智能体，也不绑定任何展示层。

## 最高原则

- 默认使用中文。
- 指令优先级：用户明确指令 > 本文件 > `.agents/skills/*/SKILL.md`。如果 Skill 与本文件冲突，以本文件为准。
- 不要删除任何文件，除非用户明确要求。
- 不要修改 `10-sources/` 下的原始资料。
- `10-sources/` 是事实来源，`20-wiki/` 是结构化知识层。
- 原始资料只保留一份：默认放 `10-sources/`；`20-wiki/` 不保存原文副本。
- 整理 wiki 可直接修改 `20-wiki/`，不需要先写计划；前提是不删除、不改写 `10-sources/` 原始文件。
- 涉及删除文件，必须用户明确要求。
- 默认使用 Markdown Wiki 双链格式，例如 [[LLM Wiki]]。
- 重要结论尽量指向来源文件，避免凭空编造。
- 新旧资料冲突时，记录到 `20-wiki/contradictions/`。
- 每次更新 `20-wiki/` 页面后，维护 `20-wiki/index.md` 和 `20-wiki/log.md`。
- 每次任务结束后，判断是否有长期价值的信息需要追加到 `40-agent/inbox.md`。
- 不要把敏感凭据写入知识库。

## 默认上下文策略

普通任务开始时：

1. 读取 `AGENTS.md`。
2. 判断任务类型。
3. 根据任务类型读取对应 Skill。
4. 不要每次任务都全量读取 `20-wiki/` 或 `30-memory/`。

## 工作流

- 整理 `00-inbox/`：使用 inbox-triage Skill，默认只生成分类计划。
- 整理 wiki：使用 wiki-ingest Skill，可直接修改 `20-wiki/`，不要删除、改写或复制 `10-sources/` 原始文件。
- 基于 wiki 提问：使用 wiki-query Skill。
- 健康检查：使用 wiki-lint Skill，只生成报告，不自动删除文件。
- 生成对外输出：使用 wiki-publish Skill。
- 整理记忆：使用 memory-maintenance Skill。
```

## 6. README.md 模板

```md
# Agent-Native Markdown 第二大脑知识库

这是一个通用的 Agent-Native Markdown 第二大脑知识库。

## 核心目录

- `00-inbox/`：临时入口
- `10-sources/`：原始资料
- `20-wiki/`：结构化知识
- `30-memory/`：Agent 外置长期记忆
- `40-agent/`：Agent 工作区
- `50-outputs/`：最终输出
- `.agents/skills/`：可迁移 Agent Skills

## 使用方式

1. 把临时资料放入 `00-inbox/`。
2. 用 `inbox-triage` 生成分类计划。
3. 确认后归档到 `10-sources/`。
4. 用 `wiki-ingest` 直接整理 `20-wiki/`。
5. 用 `wiki-query` 基于知识库提问。
6. 用 `wiki-publish` 生成对外内容。
7. 用 `memory-maintenance` 维护 `30-memory/`。
```

## 7. 基础文件模板

### 20-wiki/index.md

```md
# Wiki Index

这里是第二大脑知识库的内容地图。

## Concepts

暂无。

## Projects

暂无。

## Areas

暂无。

## Syntheses

暂无。

## Skills

- [[inbox-triage]]
- [[wiki-ingest]]
- [[wiki-query]]
- [[wiki-lint]]
- [[wiki-publish]]
- [[memory-maintenance]]
```

### 20-wiki/log.md

```md
# Wiki Log

这里记录知识库的演进日志。

## 初始化

- 初始化第二大脑目录结构。
- 创建 `AGENTS.md`。
- 创建基础 Skills。
```

### 40-agent/inbox.md

```md
# Agent Memory Inbox

这里用于临时记录 Agent 在任务结束后发现的长期价值信息。

## 未处理

暂无。

## 已归档

暂无。
```

其他基础文件可用一级标题加一句说明初始化。

## 8. Skills 模板

### inbox-triage

```md
---
name: inbox-triage
description: 当用户要求整理、扫描、识别、分类 00-inbox/ 中的文件、图片、URL、笔记、PDF 或其他未分类输入时使用。
---

# Inbox Triage Skill

目标：识别 `00-inbox/` 文件，并建议归档到 `10-sources/`。

- 默认只生成报告，不移动、不删除。
- 报告写到 `40-agent/reports/inbox-triage-YYYY-MM-DD.md`。
- 用户确认后，才移动到 `10-sources/`。
- 删除文件必须用户明确要求。
```

### wiki-ingest

```md
---
name: wiki-ingest
description: 当用户要求导入、整理、吸收、消化 10-sources/ 或 00-inbox/ 中的新资料，并将其沉淀进 20-wiki/ 时使用。
---

# Wiki Ingest Skill

目标：把资料沉淀进 `20-wiki/`。

- 可直接修改 `20-wiki/`，不需要先写计划。
- 不删除、不改写 `10-sources/` 原始文件。
- 不把原文复制到 `20-wiki/`；`20-wiki/sources/` 只放来源索引、摘要和链接。
- 重要结论尽量链接来源。
- 资料冲突时写入 `20-wiki/contradictions/`。
- 更新 `20-wiki/index.md` 和 `20-wiki/log.md`。
```

### wiki-query

```md
---
name: wiki-query
description: 当用户基于 20-wiki/ 提问、要求总结、比较、提炼路线图、生成观点，或把一次问答沉淀进 wiki 时使用。
---

# Wiki Query Skill

目标：基于 `20-wiki/` 回答问题。

- 先读 `20-wiki/index.md`，再读相关页面。
- 需要核验时再读 `10-sources/`。
- 默认中文回答，重要结论尽量给来源。
- 只有用户要求或明显有长期价值时，才沉淀到 wiki。
- 更新 wiki 后同步 `20-wiki/index.md` 和 `20-wiki/log.md`。
```

### wiki-lint

```md
---
name: wiki-lint
description: 当用户要求检查、清理、维护、去重、发现孤立页面、检查双链、更新 index/log 或健康检查 20-wiki/ 时使用。
---

# Wiki Lint Skill

目标：检查 `20-wiki/` 健康状态。

- 默认只生成报告，不删除文件。
- 报告写到 `40-agent/reports/wiki-lint-YYYY-MM-DD.md`。
- 检查断链、孤立页、重复主题、缺来源结论、`20-wiki/sources/` 原文副本。
- 小修可直接做；删除文件、大规模移动或重命名需用户确认。
```

### wiki-publish

```md
---
name: wiki-publish
description: 当用户要求把 20-wiki/ 内容转成博客、小红书、PRD、教程、演讲稿、幻灯片大纲、README 或公开发布内容时使用。
---

# Wiki Publish Skill

目标：把 `20-wiki/` 内容转成对外输出。

- 输出到 `50-outputs/` 对应目录。
- 优先读 `20-wiki/`，必要时读 `10-sources/` 核验。
- 不改写 `10-sources/`。
- 不发布敏感凭据、内部任务痕迹和未确认私人信息。
- 不整段复制原始资料。
```

### memory-maintenance

```md
---
name: memory-maintenance
description: 当用户要求整理、优化、压缩、去重、维护外置长期记忆 30-memory/，或执行每日/每周记忆维护时使用。
---

# Memory Maintenance Skill

目标：维护 `30-memory/`。

- 读取 `40-agent/inbox.md` 和相关 `30-memory/` 文件。
- 只保留长期有效的信息：偏好、决策、工作流、约束、环境、工具、坑点、开放问题。
- 不写入一次性任务细节、临时聊天记录、敏感凭据。
- 合并重复记忆；过期信息移入或标注到 `30-memory/deprecated.md`。
- 报告写到 `40-agent/reports/memory-maintenance-YYYY-MM-DD.md`。
```

## 9. 初始化后确认

初始化完成后，立即读取：

```text
AGENTS.md
.agents/skills/
```

向用户报告：

- 仓库目录。
- 创建了哪些核心目录。
- 创建或更新了哪些文件。
- 哪些已有文件被备份。
- 后续如何使用该知识库。

## 10. 完成标准

- `AGENTS.md` 已存在。
- `.agents/skills/` 下 6 个 Skill 已存在。
- `00-inbox/`、`10-sources/`、`20-wiki/`、`30-memory/`、`40-agent/`、`50-outputs/` 已存在。
- `20-wiki/index.md` 和 `20-wiki/log.md` 已存在。
- `30-memory/index.md` 已存在。
- `40-agent/tasks.md` 和 `40-agent/inbox.md` 已存在。
- Agent 已重新读取 `AGENTS.md` 和 `.agents/skills/`。
- Agent 已向用户报告初始化结果。
