# pkbase

一个用于搭建个人知识库的 Agent-Native Markdown 模板。

## 用途

`pkbase` 提供一套通用目录结构、Agent 规则和 Skills，用来初始化个人第二大脑知识库。它不绑定具体 Agent，也不绑定 Obsidian、VitePress、Docsify 等展示层。

## 核心结构

- `00-inbox/`：临时入口
- `10-sources/`：原始资料
- `20-wiki/`：结构化知识
- `30-memory/`：长期记忆
- `40-agent/`：任务报告、交接、临时记录
- `50-outputs/`：对外输出
- `.agents/skills/`：可迁移 Agent Skills

## 安装

让 Agent 读取并执行：

```text
install.md
```

初始化时需要提供目标目录，例如：

```text
/data/obsidian/vaults/main
```

## 关键规则

- 原始资料默认只放在 `10-sources/`。
- 整理 wiki 可以直接修改 `20-wiki/`。
- 不删除、不改写 `10-sources/` 下的原始文件。
- `20-wiki/` 不保存原文副本，只保存结构化知识、摘要、索引和来源链接。
