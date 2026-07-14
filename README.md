# 📚 RAG-Knowledge-QA

> 基于 RAG（检索增强生成）架构的垂直领域私有知识库问答系统

[![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)](https://python.org)
[![LangChain](https://img.shields.io/badge/LangChain-✓-green)](https://langchain.com)
[![FAISS](https://img.shields.io/badge/FAISS-✓-orange)](https://github.com/facebookresearch/faiss)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 🎯 项目背景

开源大模型（LLM）在特定学术领域存在知识更新滞后和"幻觉"（Hallucination）问题——模型会自信地编造不存在的论文、数据或结论。本项目设计并实现了一套基于 **检索增强生成（RAG）** 架构的本地化知识问答原型系统，通过外部知识库检索增强模型回答的准确性和可靠性。

---

## 🏗️ 系统架构

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  文档上传     │ ──▶ │  ETL 流水线   │ ──▶ │  向量数据库   │
│  (PDF/学术)   │     │  清洗·分块·   │     │   FAISS       │
└──────────────┘     │  向量化       │     └──────┬───────┘
                     └──────────────┘            │
                                                 ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   用户提问     │ ──▶ │  混合检索     │ ──▶ │  LLM 生成   │
│               │     │ 向量+关键词   │     │  结构化回答  │
└──────────────┘     └──────────────┘     └──────────────┘
```

---

## 🔧 技术栈

| 模块 | 技术选型 |
|------|---------|
| 文档解析 | PyMuPDF |
| 文本分块 | LangChain TextSplitter（滑动窗口） |
| 向量化 | Text Embedding Model |
| 向量数据库 | FAISS（Facebook AI Similarity Search） |
| 检索策略 | 向量语义检索 + BM25 关键词检索（混合召回） |
| 大模型 | 开源 LLM API（Qwen / ChatGLM） |
| Prompt | 结构化模板（角色设定 + Few-shot + 上下文注入） |

---

## ✨ 核心亮点

### 1. 全链路数据处理
- 使用 **PyMuPDF** 解析 PDF 学术文档
- 基于 **LangChain** 实现滑动窗口分块策略，保持语义完整性
- 搭建非结构化数据 **ETL 流水线**，处理 200+ 篇文档

### 2. 混合检索策略
- **向量语义检索**（FAISS）：捕捉语义相似性
- **关键词检索**（BM25）：精确匹配专业术语
- 双路召回 + 重排序，解决单一向量检索中专业术语召回不准的问题

### 3. Prompt 工程优化
- 设计包含**角色设定** + **少样本示例**的结构化 Prompt 模板
- 上下文窗口动态管理
- 自建测试集评估：准确率提升约 **25%**

---

## 📊 效果评估

| 指标 | 基线方案 | 优化后 | 提升 |
|------|---------|--------|------|
| 问答准确率 | ~60% | ~85% | +25% |
| 专业术语召回率 | 低 | 显著改善 | - |
| 回答相关性 | 一般 | 良好 | - |

---

## 🚀 快速开始

```bash
# 克隆仓库
git clone https://github.com/xiehhhhhhh/RAG-Knowledge-QA.git
cd RAG-Knowledge-QA

# 安装依赖
pip install -r requirements.txt

# 配置 API Key
cp .env.example .env
# 编辑 .env 填入你的 LLM API Key

# 导入文档并构建向量库
python ingest.py --doc_dir ./docs/

# 启动问答
python ask.py
```

---

## 📁 项目结构

```
RAG-Knowledge-QA/
├── ingest.py          # 文档导入 & 向量化
├── ask.py             # 问答入口
├── retriever.py       # 混合检索模块
├── prompt_template.py # Prompt 模板
├── requirements.txt
└── docs/              # 文档存放目录
```

---

## 🔮 未来规划

- [ ] 支持更多文档格式（Word、Markdown、网页）
- [ ] 引入 Reranker 模型优化检索排序
- [ ] 支持多轮对话记忆
- [ ] Web 可视化交互界面

---

## 👤 作者

**谢强** — 2026 届数据科学与大数据技术专业应届生

- 📧 2770533086@qq.com
- 🔗 专注 LLM 应用开发 / RAG 系统搭建 / 模型微调
