<h1 align="center">Hi, 我是索毅 (eastonsuo) 👋</h1>
<p align="center"><b>AI Infra Engineer</b> · 8 年 AI 平台与云原生基础设施研发经验</p>
<p align="center">专注 <b>LLM Infra</b>：RAG 检索基础设施 · Agent 运行时 · 异构算力调度</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/>
  <img src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>
</p>

---

## 🚀 主要项目 · 企业级 RAG / GraphRAG 知识检索引擎

> 面向企业知识库的端到端检索系统（百度千帆平台），支撑下游 Agent 与对话产品。

- **离线**：多模态异构文档（pdf / md / 网页 / 表格 / 图片）加工，建「段落 + 知识点」两层粒度索引——召回用细、返回用粗。
- **在线**：BM25 + 向量（HNSW）+ 知识图谱三路并发召回 → 两段加权粗排剪枝 → Cross-encoder 精排。
- **GraphRAG**（参考 LightRAG）：Elasticsearch + 图数据库双存储；自研 **多文档共建实体的删除一致性方案** —— 图谱作为可重建派生视图，删单篇文档时反查其余文档做幂等重建，不引入分布式事务。
- **成本优化**：向量降维（256 维换约 4× 提速）+ 高置信结果跳过精排省 GPU —— 在保证效果的前提下把推理成本压下来；OpenTelemetry 全链路可观测。

## 🧩 过往经历

| 项目 | 一句话 |
| --- | --- |
| **KubeSaaS 资源池平台** | 统一 Serverless 与标准 K8s 的异构算力底座，Saga 补偿保证跨系统回滚 |
| **PaddleX AI 全流程平台** | `prepare / run / sync` 三段式训练工作流引擎，插件化接入多套件 |
| **星河社区 Codelab 云 IDE** | JupyterLab 二次开发，存储 / 计算 / 应用三层解耦 + GPU 按需起停 |

## 🛠 技术栈

- **LLM Infra**：RAG · GraphRAG · 向量检索（HNSW）· Rerank · 知识图谱 · OpenTelemetry
- **云原生**：Kubernetes · Volcano · Operator · 多集群资源调度
- **后端**：Python（精通）· Go · asyncio · Celery · Redis · PostgreSQL · Elasticsearch

## 📫 联系

📧 pumpkinday2012@gmail.com

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=eastonsuo&show_icons=true&hide_border=true" height="150"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=eastonsuo&layout=compact&hide_border=true" height="150"/>
</p>
