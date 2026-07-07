# 通用 Agent-Native Markdown Knowledge Base 初始化说明

本文件只负责初始化知识库层。知识库不绑定任何具体 Agent，也不绑定任何展示层。未来可以由 Codex CLI、Claude Code、OpenCode、Hermes、OpenClaw 或其他能读写文件的 Agent 维护。

## 1. Agent 执行要求

你是负责初始化 Markdown 第二大脑知识库的 AI Agent。请严格按本文件执行。

### 1.1 询问目标目录

开始前，必须先询问用户：

```text
请提供要初始化知识库的仓库目录路径。

示例：
/data/obsidian/vaults/main

也可以输入：
.
表示当前目录。
```

获得路径后，将其记为 `REPO_DIR`。

不要擅自使用默认路径，除非用户明确提供。

### 1.2 检查目录

拿到 `REPO_DIR` 后：

1. 如果目录不存在，询问用户是否创建。
2. 如果目录存在，继续初始化。
3. 不要删除目录中的任何已有文件。
4. 如果将要写入的文件已存在，不要直接覆盖。
5. 覆盖前必须创建备份，备份格式为：`原文件名.bak-YYYYMMDD-HHMMSS`。

### 1.3 初始化 Git

进入 `REPO_DIR` 后：

1. 如果还不是 Git 仓库，执行 `git init`。
2. 不要自动 `git push`。
3. 初始化完成后，可以询问用户是否创建一次本地 commit。
4. 未经用户确认，不要自动提交。

### 1.4 创建目录和文件

请在 `REPO_DIR` 下创建本文件定义的目录和文件。

要求：

- 不要在 `00-inbox/` 中创建示例文件。
- 不要在 `10-sources/` 中创建示例文件。
- 不要创建虚假的文章、图片、PDF、URL 或原始资料。
- 可以创建必要的索引文件、规则文件、Skill 文件和空白模板文件。
- 所有 Markdown 默认使用中文。
- 不要写入任何敏感凭据。

### 1.5 初始化后加载规则

初始化完成后，必须立即读取：

```text
AGENTS.md
.agents/skills/
```

然后向用户报告：

1. 创建了哪些目录。
2. 创建或更新了哪些文件。
3. 哪些已有文件被备份。
4. 后续如何使用这个知识库。
5. 后续 Agent 如何读取 `AGENTS.md` 和 Skills。

## 2. 目标目录结构

```text
REPO_DIR/
├── AGENTS.md
├── README.md
├── 00-inbox/
├── 10-sources/
│   ├── articles/
│   ├── links/
│   ├── papers/
│   ├── books/
│   ├── notes/
│   ├── screenshots/
│   ├── images/
│   ├── pdfs/
│   ├── audio/
│   ├── video/
│   ├── code/
│   ├── chats/
│   ├── assets/
│   └── metadata/
├── 20-wiki/
│   ├── index.md
│   ├── log.md
│   ├── home.md
│   ├── concepts/
│   ├── entities/
│   ├── projects/
│   ├── areas/
│   │   ├── AI/
│   │   ├── 运维/
│   │   ├── 投资/
│   │   ├── 软件开发/
│   │   └── 个人成长/
│   ├── questions/
│   ├── syntheses/
│   ├── contradictions/
│   ├── sources/
│   └── skills/
│       ├── index.md
│       ├── inbox-triage.md
│       ├── wiki-ingest.md
│       ├── wiki-query.md
│       ├── wiki-lint.md
│       ├── wiki-publish.md
│       └── memory-maintenance.md
├── 30-memory/
│   ├── index.md
│   ├── profile.md
│   ├── preferences.md
│   ├── project-state.md
│   ├── architecture.md
│   ├── decisions.md
│   ├── workflows.md
│   ├── pitfalls.md
│   ├── constraints.md
│   ├── open-questions.md
│   ├── prompts.md
│   ├── tools.md
│   ├── environments.md
│   ├── evaluation.md
│   └── deprecated.md
├── 40-agent/
│   ├── tasks.md
│   ├── inbox.md
│   ├── reports/
│   ├── logs/
│   ├── handoffs/
│   └── prompts/
├── 50-outputs/
│   ├── blogs/
│   ├── xiaohongshu/
│   ├── prd/
│   ├── slides/
│   ├── scripts/
│   ├── tutorials/
│   └── readme/
└── .agents/
    └── skills/
        ├── inbox-triage/
        │   └── SKILL.md
        ├── wiki-ingest/
        │   └── SKILL.md
        ├── wiki-query/
        │   └── SKILL.md
        ├── wiki-lint/
        │   └── SKILL.md
        ├── wiki-publish/
        │   └── SKILL.md
        └── memory-maintenance/
            └── SKILL.md
```

## 3. 目录职责

### 00-inbox/

临时收集箱。用户可以随便往这里放文件、图片、PDF、URL、临时 Markdown、截图、聊天记录、语音转文字、代码片段、网页剪藏或其他未分类资料。

这里不需要用户提前分类。后续由 Agent 使用 `inbox-triage` Skill 自动识别、分类和规划。

### 10-sources/

原始资料区。这里放未被 AI 精炼、改写、总结后的原始资料。默认只读。

分类包括：文章、链接、论文、书摘、原始个人笔记、截图、图片、PDF 原件、音频、视频、代码片段、聊天记录、附件、来源元信息。

不要修改、删除、重写 `10-sources/` 里的原始资料。

### 20-wiki/

精炼后的结构化知识库。这是知识库核心。

包括知识地图、演进日志、首页、概念、实体、项目、长期领域、长期问题、综合分析、冲突观点、来源摘要、Skill 方法论说明。

### 30-memory/

Agent 的外置长期记忆。这里不是知识本体，而是 Agent 为了长期服务用户和维护知识库需要记住的稳定信息。

包括记忆索引、项目相关用户画像、用户偏好、当前项目状态、系统架构、关键决策、可复用流程、踩坑记录、安全边界、未决问题、好用提示词、工具链说明、环境信息、评估标准、已废弃方案。

### 40-agent/

Agent 工作区。包括任务、临时记忆、报告、日志、长任务交接、常用提示词。

### 50-outputs/

最终输出目录。这里放对外可用的成品，例如博客、小红书文案、PRD、幻灯片大纲、脚本、教程、项目 README。

### .agents/skills/

可迁移 Skill 实现。这些 Skill 不绑定任何具体 Agent。其他 Agent 也可以读取并执行。

## 4. 初始化命令参考

Agent 可以使用以下命令创建目录。请先把 `REPO_DIR` 替换为用户提供的真实路径。

```bash
cd "$REPO_DIR" || exit 1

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
  20-wiki/areas/AI \
  20-wiki/areas/运维 \
  20-wiki/areas/投资 \
  20-wiki/areas/软件开发 \
  20-wiki/areas/个人成长 \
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

## 5. 需要创建的核心文件

必须创建：

```text
AGENTS.md
README.md
20-wiki/index.md
20-wiki/log.md
20-wiki/home.md
20-wiki/skills/index.md
20-wiki/skills/inbox-triage.md
20-wiki/skills/wiki-ingest.md
20-wiki/skills/wiki-query.md
20-wiki/skills/wiki-lint.md
20-wiki/skills/wiki-publish.md
20-wiki/skills/memory-maintenance.md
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

## 6. AGENTS.md 内容

请创建 `AGENTS.md`，内容如下：

```md
# AGENTS.md

你正在维护一个通用的 Agent-Native Markdown 第二大脑知识库。

这个知识库不绑定任何单一智能体，也不绑定任何展示层。

## 最高原则

- 默认使用中文。
- 优先给可落地、可执行、可审查的结果。
- 不要删除任何文件，除非用户明确要求。
- 不要修改 `10-sources/` 下的原始资料。
- `10-sources/` 是事实来源，`20-wiki/` 是结构化知识层。
- `30-memory/` 是长期记忆，不是临时聊天记录垃圾桶。
- `40-agent/` 是任务、日志、报告、交接和临时记忆碎片的工作区。
- `50-outputs/` 是对外输出区。
- 大规模移动、重命名、重写文件前，必须先生成计划到 `40-agent/reports/`。
- 默认使用 Markdown Wiki 双链格式，例如 [[LLM Wiki]]。
- 重要结论尽量指向来源文件，避免凭空编造。
- 如果发现新资料和旧页面冲突，不要直接覆盖旧结论，先记录到 `20-wiki/contradictions/`。
- 每次更新 `20-wiki/` 页面后，维护 `20-wiki/index.md` 和 `20-wiki/log.md`。
- 每次任务结束后，判断是否有长期价值的信息需要追加到 `40-agent/inbox.md`。
- 不要把敏感凭据写入知识库。

## 默认上下文策略

不要每次任务都全量读取 `20-wiki/` 或 `30-memory/`。

普通任务开始时：

1. 读取 `AGENTS.md`。
2. 判断任务类型。
3. 根据任务类型读取对应 Skill：
   - 整理 `00-inbox/`：读取 `.agents/skills/inbox-triage/SKILL.md`
   - 导入资料到 wiki：读取 `.agents/skills/wiki-ingest/SKILL.md`
   - 基于 wiki 回答问题：读取 `.agents/skills/wiki-query/SKILL.md`
   - 健康检查：读取 `.agents/skills/wiki-lint/SKILL.md`
   - 生成对外输出：读取 `.agents/skills/wiki-publish/SKILL.md`
   - 整理长期记忆：读取 `.agents/skills/memory-maintenance/SKILL.md`
4. 如果任务涉及长期上下文、历史决策、个人大脑系统、知识库维护，再读取：
   - `30-memory/index.md`
   - `30-memory/project-state.md`
   - `30-memory/decisions.md`
   - `20-wiki/index.md`

## 工作流

### Inbox Triage

整理、扫描、分类、识别 `00-inbox/` 时，使用 inbox-triage Skill。默认只生成分类计划，不直接移动、删除或重命名。分类计划输出到 `40-agent/reports/`。用户确认后，才把原始资料移动到 `10-sources/` 对应目录。

### Wiki Ingest

导入、整理 `10-sources/` 或 `00-inbox/` 文件时，使用 wiki-ingest Skill。默认不修改、删除或重写原始文件。更新 `20-wiki/index.md` 和 `20-wiki/log.md`，报告输出到 `40-agent/reports/`。

### Wiki Query

基于知识库提问时，使用 wiki-query Skill。先读取 `20-wiki/index.md`，再读取相关页面。必要时再读取 `10-sources/`。

### Wiki Lint

健康检查时，使用 wiki-lint Skill。只生成报告，不自动删除、大规模重命名或移动文件。

### Wiki Publish

生成博客、小红书、PRD、教程、演讲稿、README 等时，使用 wiki-publish Skill。输出到 `50-outputs/` 对应目录。

### Memory Maintenance

整理记忆时，使用 memory-maintenance Skill。读取 `40-agent/inbox.md`，合并到 `30-memory/`，生成报告到 `40-agent/reports/`。

## 完成标准

每次任务完成后，输出：

- 做了什么
- 新增或修改了哪些文件
- 是否更新了 `20-wiki/index.md`
- 是否更新了 `20-wiki/log.md`
- 是否追加了 `40-agent/inbox.md`
- 是否发现冲突或过期信息
- 是否有需要用户确认的问题
- 下一步建议
```

## 7. README.md 内容

请创建 `README.md`，内容如下：

```md
# Agent-Native Markdown 第二大脑知识库

这是一个通用的 Agent-Native Markdown 第二大脑知识库。

## 核心目录

- `00-inbox/`：临时输入区
- `10-sources/`：原始资料区，只读
- `20-wiki/`：精炼后的结构化知识库
- `30-memory/`：Agent 外置长期记忆
- `40-agent/`：Agent 工作区
- `50-outputs/`：最终输出区
- `.agents/skills/`：可迁移的 Agent Skills

## 使用方式

1. 随手文件、URL、图片、临时笔记放入 `00-inbox/`。
2. 让 Agent 使用 `inbox-triage` 对 inbox 进行识别和分类。
3. 原始资料归档到 `10-sources/`。
4. 让 Agent 使用 `wiki-ingest` 把资料精炼进 `20-wiki/`。
5. 通过 `wiki-query` 基于知识库提问。
6. 通过 `wiki-publish` 生成博客、PRD、小红书、教程等输出。
7. 通过 `memory-maintenance` 定期维护 `30-memory/`。

## Agent 规则

所有 Agent 应先读取 `AGENTS.md`，再根据任务类型读取 `.agents/skills/` 下的对应 Skill。
```

## 8. 基础文件模板

创建以下基础文件，内容可以使用对应标题加一句说明。

### 20-wiki/index.md

```md
# Wiki Index

这里是第二大脑知识库的内容地图。

## Concepts

暂无。

## Projects

暂无。

## Areas

- [[AI]]
- [[运维]]
- [[投资]]
- [[软件开发]]
- [[个人成长]]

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
- 创建 AGENTS.md。
- 创建基础 Skills。
```

### 20-wiki/home.md

```md
# 第二大脑首页

这是第二大脑知识库首页。
```

### 30-memory/index.md

```md
# Memory Index

这里是 Agent 外置长期记忆的索引。

- [[profile]]
- [[preferences]]
- [[project-state]]
- [[architecture]]
- [[decisions]]
- [[workflows]]
- [[pitfalls]]
- [[constraints]]
- [[open-questions]]
- [[prompts]]
- [[tools]]
- [[environments]]
- [[evaluation]]
- [[deprecated]]
```

### 40-agent/tasks.md

```md
# Agent Tasks

## 待执行

暂无。

## 已完成

暂无。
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

## 9. Skills 内容

请为 `.agents/skills/` 下每个 Skill 创建 `SKILL.md`。

### inbox-triage/SKILL.md

```md
---
name: inbox-triage
description: 当用户要求整理、扫描、识别、分类 00-inbox/ 中的文件、图片、URL、笔记、PDF 或其他未分类输入时使用。
---

# Inbox Triage Skill

目标：把 00-inbox/ 中的混合输入识别为可管理的原始资料，并建议归档到 10-sources/ 的合适目录。

默认只生成计划，不直接移动或删除文件。

输出报告到：40-agent/reports/inbox-triage-YYYY-MM-DD.md
```

### wiki-ingest/SKILL.md

```md
---
name: wiki-ingest
description: 当用户要求导入、整理、吸收、消化 10-sources/ 或 00-inbox/ 中的新资料，并将其沉淀进 20-wiki/ 时使用。
---

# Wiki Ingest Skill

目标：把新资料编译进 20-wiki/，而不是简单总结。

禁止修改 10-sources/ 下的原始资料。

必须更新 20-wiki/index.md 和 20-wiki/log.md。

输出报告到：40-agent/reports/
```

### wiki-query/SKILL.md

```md
---
name: wiki-query
description: 当用户基于 20-wiki/ 提问、要求总结、比较、提炼路线图、生成观点，或把一次问答沉淀进 wiki 时使用。
---

# Wiki Query Skill

目标：基于已有 20-wiki/ 回答问题，并把有长期价值的问答沉淀为知识资产。

先读取 20-wiki/index.md，再读取相关页面。
```

### wiki-lint/SKILL.md

```md
---
name: wiki-lint
description: 当用户要求检查、清理、维护、去重、发现孤立页面、检查双链、更新 index/log 或健康检查 20-wiki/ 时使用。
---

# Wiki Lint Skill

目标：检查 20-wiki/ 的健康状态，而不是创作新内容。

默认只生成报告，不自动删除、大规模重命名或移动文件。

输出报告到：40-agent/reports/wiki-lint-YYYY-MM-DD.md
```

### wiki-publish/SKILL.md

```md
---
name: wiki-publish
description: 当用户要求把 20-wiki/ 内容转成博客、小红书、PRD、教程、演讲稿、幻灯片大纲、README 或公开发布内容时使用。
---

# Wiki Publish Skill

目标：从 20-wiki/ 中提炼对外输出，而不是直接复制内部笔记。

输出到 50-outputs/ 对应目录。
```

### memory-maintenance/SKILL.md

```md
---
name: memory-maintenance
description: 当用户要求整理、优化、压缩、去重、维护外置长期记忆 30-memory/，或执行每日/每周记忆维护时使用。
---

# Memory Maintenance Skill

目标：维护显式长期记忆 30-memory/，把 40-agent/inbox.md 中的高价值内容去重、分类、压缩后归入 30-memory/。

不要把一次性任务细节写入 30-memory/。

输出报告到：40-agent/reports/memory-maintenance-YYYY-MM-DD.md
```

## 10. 初始化完成后的确认动作

完成目录和文件创建后，Agent 必须读取：

```text
AGENTS.md
.agents/skills/
```

然后向用户输出：

```text
第二大脑知识库已初始化。

仓库目录：
<REPO_DIR>

已创建核心目录：
- 00-inbox/
- 10-sources/
- 20-wiki/
- 30-memory/
- 40-agent/
- 50-outputs/
- .agents/skills/

已创建核心规则：
- AGENTS.md
- .agents/skills/*/SKILL.md

后续使用方式：
1. 把临时资料丢进 00-inbox/。
2. 执行 inbox-triage，先生成分类计划。
3. 确认后归档到 10-sources/。
4. 再执行 wiki-ingest，把有价值资料沉淀进 20-wiki/。
5. 需要查询时执行 wiki-query。
6. 需要输出博客/PRD/小红书时执行 wiki-publish。
7. 定期执行 memory-maintenance 维护 30-memory/。
```

## 11. 安装完成标准

当以下条件满足时，视为初始化成功：

- `AGENTS.md` 已创建。
- `.agents/skills/` 下 6 个 Skill 已创建。
- `00-inbox/` 已存在。
- `10-sources/` 已存在。
- `20-wiki/index.md` 已存在。
- `20-wiki/log.md` 已存在。
- `30-memory/index.md` 已存在。
- `40-agent/tasks.md` 已存在。
- `40-agent/inbox.md` 已存在。
- `50-outputs/` 已存在。
- Agent 已重新读取 `AGENTS.md`。
- Agent 已报告后续使用方式。
