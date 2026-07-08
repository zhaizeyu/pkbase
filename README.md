# pkbase

一个用于搭建个人知识库的 Agent-Native Markdown 模板。

`pkbase` 提供一套通用目录结构和 Agent Skills，用来初始化个人第二大脑知识库。它不绑定具体 Agent，也不绑定 Obsidian、VitePress、Docsify 等展示层，可以用任意 Markdown 编辑器和 Git 工作流维护。

## 适合做什么

- 收集网页、PDF、图片、会议记录和临时想法
- 把原始资料整理成可查询、可链接的 wiki 页面
- 为 Agent 提供稳定的长期记忆和项目上下文
- 从已有知识生成博客、PRD、教程、演讲稿等输出

## 目录结构

```text
00-inbox/      临时输入
10-sources/    原始资料
20-wiki/       结构化知识
30-memory/     长期记忆
40-agent/      Agent 工作记录
50-outputs/    对外输出
.agents/       Agent Skills
```

## 安装

让 Agent 读取并执行：

```text
install.md
```

初始化时提供目标目录，例如：

```text
/data/obsidian/vaults/main
```

## 快速开始

1. 把新资料放进 `00-inbox/`。
2. 让 Agent 整理 inbox，判断资料类型和去向。
3. 将原始资料归档到 `10-sources/`。
4. 让 Agent 把资料沉淀到 `20-wiki/`。
5. 基于 `20-wiki/` 提问、总结、比较或生成输出。
6. 定期维护 `30-memory/`，保留长期有价值的偏好、决策和项目状态。

## 常用请求

```text
帮我整理 00-inbox/ 里的新资料
把 10-sources/ 里的这份资料吸收到 wiki
基于 wiki 总结一下这个主题
检查 20-wiki/ 有没有孤立页面或重复页面
把这个 wiki 页面改写成一篇博客
整理长期记忆并生成维护报告
```

## 使用建议

- `10-sources/` 保存原始资料，`20-wiki/` 保存整理后的知识。
- 知识页面优先使用 Markdown 和双链，便于迁移和长期维护。
- 对外发布内容放到 `50-outputs/`，避免和知识库内部页面混在一起。
