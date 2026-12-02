# 链易配 LianYiPei

> 面向产业链上下游的 B2B 供需撮合平台，内置供应链智能助手 Agent「链小易 / BizMind」。

打通 **企业入驻 → 意图解析 → 智能匹配 → 报价比价 → 合同 → 发票 → 风控告警** 全链路，让供需双方从"搜关键词"变成"说需求"。

---

## 核心能力

### 1. 供应链智能助手 Agent（链小易）
基于 LangChain 的任务编排器，用三层状态模型管理一次完整的自动化流程：

| 层 | 作用 |
|---|---|
| Session | 一次用户会话，承载多轮对话上下文 |
| Task | 会话内拆解出的可执行任务 |
| Run | 单次执行实例，记录输入、工具调用、产出与事件 |

- **人工审批节点**：涉及报价、合同等不可逆动作时暂停，等待人工确认后继续
- **事件流**：每次状态变更落 Event 表，可回放、可审计
- **模型路由**：本地 Ollama / 云端 DeepSeek 双通道，默认不主动调用外部模型，云端不可用时回落规则引擎，保证输出确定性

### 2. RAG 知识库
```
PyPDFLoader 加载 → RecursiveCharacterTextSplitter 切分
→ HuggingFace Embeddings 向量化 → Chroma 持久化 → retrieval chain 问答
```
支持多语言嵌入模型（默认 `paraphrase-multilingual-MiniLM-L12-v2`），用于企业资料、政策文件、招投标文档的问答。

### 3. 智能匹配（四级链路）
```
规则兜底 → CLIP 向量召回 → LLM 语义重排 → 排序模型打分
```
- 规则层保证冷启动可用
- CLIP 多模态向量 + FAISS 索引负责召回
- LLM 处理长尾品类下的语义歧义
- 排序模型对候选做最终打分
- 每级可单独降级，不依赖单一通道

### 4. 自然语言查库（Text-to-SQL）
- OpenAI 兼容接口 + 本地 Ollama 双通道
- 规则匹配三级降级：模型不可用时仍可通过规则查询
- 面向非技术用户的"用人话查数据库"

### 5. 产业链图谱
Neo4j 存储企业上下游关系，NetworkX 实现：
- PageRank 节点重要性
- Louvain 社区发现
- 上下游关键路径分析

图谱结果作为结构化上下文回喂给 LLM，提升撮合的行业相关性。

### 6. 风控
- 信用评分引擎（多因子加权）
- 告警引擎：多级阈值触发、告警分发、工单工作流流转
- 企业资质核验与数据授权

---

## 技术栈

| 层 | 技术 |
|---|---|
| 后端 | Python · Flask · SQLAlchemy · Alembic |
| LLM | LangChain · DeepSeek · Ollama · OpenAI 兼容接口 |
| RAG | Chroma · FAISS · HuggingFace Embeddings · PyPDF |
| 数据 | MySQL · Neo4j · NetworkX |
| 算法 | CLIP 多模态匹配 · 排序模型 · GNN · 时序预测 · 多臂老虎机 |
| 前端 | Jinja2 · Bootstrap 5 · ECharts · AntV G2 |
| 部署 | Docker · Nginx · 宝塔面板 · GitHub Actions |

---

## 目录结构

```
app/
├── applications/          # 业务域（分层：路由 → 服务 → 模型）
│   ├── enterprise/        # 企业入驻、画像、资质核验、线索
│   ├── matching/          # 匹配：规则 / CLIP / LLM 重排 / 排序
│   ├── fulfillment/       # 履约：报价、合同、订单、发票、协作
│   └── risk/              # 风控：信用评分、告警、工作流
├── routes/                # Flask 蓝图路由
├── services/              # 通用服务层
│   ├── chain_xiaoyi/      # Agent 编排器 + 模型路由 + 规则引擎
│   ├── rag_service.py     # PDF RAG 入库
│   ├── llm_query.py       # Text-to-SQL
│   ├── graph_algorithms.py# 图算法
│   └── forecaster.py      # 时序预测
├── models.py              # SQLAlchemy 模型
└── templates/             # Jinja2 模板
model_service/             # 独立模型服务
ollama/                    # 本地模型配置
migrations/                # Alembic 迁移
frontend/                  # 前端资源
tests/                     # 52 个测试文件
docs/                      # 架构与设计文档
```

---

## 文档

| 文档 | 内容 |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | 分层架构、模块职责、数据流 |
| [TECH_STACK.md](TECH_STACK.md) | 技术选型与各 AI 能力的实现状态 |
| [DESIGN.md](DESIGN.md) | 产品与交互设计 |
| [DATA_GUIDE.md](DATA_GUIDE.md) | 数据模型与导入规范 |
| [MODEL_SERVICE.md](MODEL_SERVICE.md) | 模型服务接口说明 |

---

## 快速开始

```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 配置环境变量（参考 .env.example）
cp .env.example .env

# 3. 初始化数据库
flask db upgrade

# 4. 启动
python run.py
```

本地模型（可选）：
```bash
ollama serve
ollama create bizmind -f Modelfile
```

---

## 测试

```bash
pytest
```

覆盖匹配链路、履约流程、风控引擎、Agent 编排与 RAG 入库。

---

## 说明

- 仓库内含竞赛项目书与演示素材，仅供项目背景参考。
- 涉及企业数据的部分已做脱敏，不含真实客户信息。
