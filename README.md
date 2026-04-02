姓名: 陈雨轩

电话: +86 18980458046		邮箱: bruce123asn@gmail.com 		GitHub: https://github.com/burceasn

性别男 年龄 22 籍贯四川

教育背景: 

电子科技大学			成都, 中国
电子信息工程 本科		2023.9 - 2027.6

主修课程: 编程导论(95), 人工智能与机器学习(95), Python语言程序设计及其应用(86), 信号与系统(88), 微积分I(92), 微积分II(84), 走近人工智能(86)

项目经历:

## 科研项目

**电子科技大学, 计算机学院** | 2024/7 - 2025/3

**参与发表IJCAI论文**: [Conversational Exploration of Literature Landscape with LitChat](https://doi.org/10.48550/arXiv.2505.23789)

负责RAG检索系统与知识图谱构建的核心设计，主要技术贡献：

**LLM工程能力**：
- 使用**Function Calling**实现结构化信息抽取，设计严格的JSON Schema约束输出格式
- 支持多LLM Provider切换（DeepSeek/OpenAI/Ollama），统一API调用接口
- 设计多级缓存系统，避免重复LLM调用，显著降低Token成本

**知识图谱Agent架构**：
- 实现层次化实体提取策略，区分论文特定实体 vs 可复用概念实体
- 1-10分关系强度量化机制，支持Agent推理时的权重传播
- 基于Levenshtein距离自动合并相似实体，解决命名不一致问题
- Harmonic Credit Model计算作者贡献权重

**RAG检索设计**：
- **混合检索架构**：语义向量（Embeddings）+ 关键词匹配 + 知识图谱关系推理
- **QA-GAP创新解决**：发现embedding model为instruction-aware类型，编写针对性instruction prefix解决语义不对称问题，显著提升召回率

---

## 个人项目

### 1. Crypto-Skill: AI Agent Skill设计与开发

**项目链接**: https://github.com/burceasn/crypto-skill | **下载量**: 仅clawhub平台100+

面向AI Agent设计的Skill，深入理解Agent工具链架构：

**Skill架构设计**（核心贡献）：

- **SKILL.md规范定义**：设计触发条件、工具边界、参数提取规则，遵循Agent Skill标准
- **AI-Ready输出**：所有命令输出标准化JSON，便于LLM解析与管道处理
- **计算/数据分离**：TechnicalAnalysis纯计算模块设计，不访问网络，支持MCP工具链集成
- **触发词映射**：设计"BTC价格"→inst_id="BTC-USDT"等参数提取规则，优化Agent理解

**Agent工具链理解**：
- 理解Skill → Agent → Tool的调用流程
- 设计Skill边界：明确数据获取（Skill职责）vs 信号解读（Agent职责）vs 决策执行（Agent策略）
- CLI入口设计，深度Agent集成

**工程实现**：对接OKX API + alternative.me，提供市场数据获取能力（具体技术指标略）

---

### 2. China-Stock-Analysis-MCP: MCP协议深度实践

**项目用途**: 参加科大讯飞Agent Building比赛 | **技术栈**: FastMCP / Python

深入实践MCP（Model Context Protocol）协议，理解Agent工具标准化：

**MCP协议实现**：

- **双模式架构**：基于FastMCP框架，实现stdio模式（本地Claude Desktop集成）和HTTP流式模式（云端部署如讯飞星辰、阿里百炼）
- **三大工具定义**：设计`get_stock_technical_snapshot`、`get_income_data`、`read_candles_type`三个MCP Tool
- **Tool接口设计**：定义清晰的参数Schema、返回JSON结构、错误处理机制
- **云端部署优势**：基于Tushare Token认证（非爬虫），适合MCP服务对外提供，避免反爬拦截

**Agent工具设计思想**：

- **信号语义化**：将技术指标转换为LLM可理解的标签（超买/超卖、金叉/死叉），优化Agent理解
- **智能输入解析**：支持公司名称/代码/模糊匹配多种输入，降低Agent调用门槛
- **缓存机制**：本地缓存+半年自动刷新，减少API调用频率

**Claude Desktop集成配置**：

```json
{
  "mcpServers": {
    "china-stock-analysis": {
      "command": "uvx",
      "args": ["china-stock-analysis-mcp"],
      "env": { "TUSHARE_TOKEN": "..." }
    }
  }
}
```

---

### 3. AI Agent平台架构深度理解

深入理解主流Agent平台的架构设计与工具集成机制：

**平台架构理解**：
- **Claude Code / OpenCode**：理解Plan-Execute架构、Skill加载机制、工具调用流程
- **MCP协议**：理解stdio/HTTP传输模式、Tool/Resource/Prompt三种能力定义
- **Skill设计**：理解触发条件定义、参数提取规则、职责边界划分

**Agent架构关键概念**：
- **Tool vs Skill vs MCP**：理解三者的定位差异与集成方式
- **Function Calling**：理解JSON Schema约束、结构化输出、多轮调用
- **Agent循环**：理解Plan → Execute → Observe → Reflect的执行循环
- **上下文管理**：理解Session、Memory、Knowledge的持久化机制

其他技能: 

语言能力: 雅思7, 其中口语6.5

编程能力: 熟悉python, JavaScript 语言, ai 辅助编程
