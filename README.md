<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-hero-light.svg">
  <img alt="he2542 — building high-concurrency backends and observable AI Agent systems" src="./assets/profile-hero-light.svg" width="100%">
</picture>

<p align="center">
  <strong>后端与 AI Agent 开发者，专注 Python 高并发后端、多智能体工作流与 RAG 检索系统，注重可复现评测与工程闭环。</strong>
</p>

<p align="center">
  <a href="https://www.mzrc.online">技术博客</a>
  ·
  <a href="https://github.com/he2542?tab=repositories&amp;type=source">全部项目</a>
</p>

## About · 关于我

- 正在关注：高并发后端架构、Multi-Agent 编排验证、RAG 混合检索与可观测性工程
- 习惯从真实瓶颈出发，用压测基线、消融实验与自动化测试推动方案落地
- 持续在个人博客沉淀后端与 AI Agent 工程实践笔记

**Core stack** — `Python` · `FastAPI` · `MySQL` · `PostgreSQL` · `Redis` · `LangGraph` · `RAG` · `Vue 3` · `Docker`

## Selected Work · 个人作品

### [景区限量票务高并发后端 · Scenic Ticket Booking](https://github.com/he2542/scenic-ticket-booking)

面向高并发抢票场景的纯后端工程项目，覆盖百万级 MySQL 索引与游标分页优化、Redis 四级缓存与 Lua 原子扣库存防超卖、Redis Streams 异步削峰、状态机 CAS 流转及故障注入对账补偿，附完整 V1/V2 压测对照。

`Python` · `FastAPI` · `MySQL 8.4` · `Redis 7 (Lua / Streams)` · `SQLAlchemy 2.0` · `k6`

[查看项目 →](https://github.com/he2542/scenic-ticket-booking)

### [行迹 · 多智能体旅行规划系统](https://github.com/he2542/xingji-travel-planner)

基于 DAG 状态机与多 Agent 协作的可观察旅行规划工作台，具备结构化 10 规则 Verifier 局部修复、上下文压缩、SQLite Checkpoint 断点续跑、MCP 工具协议接入与 Langfuse 全链路观测能力。

`Python` · `LangGraph` · `FastAPI` · `SQLite` · `MCP` · `Langfuse` · `Vue 3`

[查看项目 →](https://github.com/he2542/xingji-travel-planner)

### [RAG 智能客服检索引擎 · Robot RAG](https://github.com/he2542/robot-rag-customer-service)

面向机器人售后排障场景的 RAG 问答系统，基于 PostgreSQL 17 实现 pgvector（HNSW）+ tsvector（GIN）双路混合检索、RRF 融合、模型精排拒答与原生 SSE 流式输出，并完成大样本分层消融与忠实度评测。

`FastAPI` · `PostgreSQL / pgvector` · `Hybrid RAG` · `Rerank` · `SSE` · `Vue 3`

[查看项目 →](https://github.com/he2542/robot-rag-customer-service)

## Writing · 技术博客

我在个人博客 [L-Morning's Blog](https://www.mzrc.online) 持续记录后端开发、RAG 检索优化与 Multi-Agent 工程实践，希望把排查与实验过程整理成可复用的参考。

## Connect

如果你也在做高并发后端、AI Agent 工程或 RAG 评测优化，欢迎通过 [GitHub](https://github.com/he2542) 或 [个人博客](https://www.mzrc.online) 交流。
