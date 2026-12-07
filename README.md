# 蔡超

AI Agent 工程化 · LLM × 符号音乐 · 杭州

浙江师范大学 · 电子信息（软件工程与大模型应用）在读
[c1156269458@gmail.com](mailto:c1156269458@gmail.com) · [github.com/kuangxiaoc](https://github.com/kuangxiaoc)

> 把大模型能力落到能跑通、可验证、可维护的系统里，而不是停在 demo。

## 关于

本科人工智能，研究生转向软件工程与大模型应用。工作集中在三条线：

- **编排** — Agent 工作流：LangGraph / LangChain 状态机、工具调用、结果校验与重试，处理不确定的模型输出。
- **摄入** — 文档结构化抽取：PDF → 结构化数据，规则匹配与大模型判定结合，并发、限流、断点续跑。
- **检索** — 图谱与双路召回：语义检索 + Cypher 图查询，补上纯向量检索缺失的结构信息。

科研侧在 LLM 与音乐生成的交叉方向：用 Agent 从模型偏好排名中抽取可解释规则，再用确定性验证器自动验证与修复。

## 作品

### CodeGraph Pilot

2025.11 — 至今 · Python · Neo4j · LangGraph · MCP

基于 AST 静态分析与知识图谱的代码影响分析 Agent。Python `ast` → Neo4j 代码知识图谱，LangGraph 四阶段状态机（抽取 → 检索 → 生成 → 审查），以单一 MCP 工具对外暴露。

218 个离线单测 · 幻觉率 3.6% · grounding recall 100%（n=30）

### 建筑资料智能提取

2026.01 — 2026.03 · LangChain · Pydantic · Asyncio

Agent 开发实习。独立开发「分类 → 识别 → 校验 → 抽取 → 合并」五步流水线，Asyncio 并发 + 缓存 / 限流 / 重试 / 断点续跑，动态数据模型支持多类资料。

### 音乐规则挖掘

2026.05 · LLM-Agent · Tokenization · Verifier

科研项目，已投稿。LLM-Agent 从神经网络偏好排名中自动提取可解释音乐规则；设计 BAR / Onset / Pitch / Duration 符号 Token 方案；确定性验证器闭环修复。

## 技术

- Agent：LangGraph · LangChain · 工具调用 · 状态机编排 · Critic 校验 · 重试与工作流拆解
- RAG：RAG / GraphRAG · Neo4j · Cypher · 语义检索 · 图关系链路追踪
- 工程：Python · FastAPI · PostgreSQL · Pydantic · Asyncio · Docker · Git
- 模型：PyTorch · Transformer · REMI / 符号 Tokenization · RLHF / DPO 基础

## 开源

**[resume-builder](https://github.com/kuangxiaoc/resume-builder)** · MIT

跨 agent 简历生成 skill：按 JD 从个人 `profile.yaml` 裁剪改写，输出 1 页 A4 LaTeX 简历 PDF。支持 Claude Code / Codex / WorkBuddy，契约 / 模板 / 脚本三层拆分。

## 数据

[![GitHub Roast 评分卡](https://ghfind.com/api/card/mini/kuangxiaoc?lang=zh)](https://ghfind.com/u/kuangxiaoc?ref=badge)

[![Tokens Stats](https://tokens.ci/api/embed/kuangxiaoc/svg?theme=light&template=graph&color=blue&today=1&rank=percent&tokens=compact&cost=compact)](https://tokens.ci/u/kuangxiaoc)

---

简历 PDF 可邮件索取。

最后更新：2026.12
