# Simon Ma · 马贺

**Forward Deployed Engineer** — 把模型能力扎进业务现场，做出能上线、能算账、能追溯的东西。

10 年金融 IT 交付（花旗 / CLPS 驻场），做过银行财富管理、投资者适当性、风险画像等强合规系统；
近一年独立完成三个可运行的 AI POC，覆盖 **业务侧 RAG / AI 基础设施 / 音频算法** 三个方向。

---

## 三个 POC

| 项目 | 一句话 | 关键数字 |
|---|---|---|
| **[RiskMind](https://github.com/simonma-max/riskmind-poc)** | 从 A 股年报原文生成**带页码引用**的五维风险评分 | 4 家公司 / 58 条结论全部可溯源；检索 Recall@5 12/12 |
| **[Nano Gateway](https://github.com/simonma-max/nano-gateway-poc)** | 配置驱动的 LLM API 网关，15 步请求管道 | 1000+ 测试；限流实测 200×48 / 429×32 |
| **[Meeting Diar](https://github.com/simonma-max/meeting-diar-poc)** | 长会议音频的说话人分离：切分 + 聚类 + 桥接仲裁 | DER 24.5%（不含重叠帧）/ 39.7%（全帧） |

三个项目共同的取向：**结论要能落回原文，数字要能复现，边界要写清楚**。

---

## 我在现场做什么

| 能力 | 具体做法 |
|---|---|
| **需求翻译** | 把"我们想用大模型做风控"拆成可验收的五维框架，每维定义证据来源和打分口径 |
| **AI 工作流** | RAG（父子分块 / 混合检索 / RRF / 重排 / 引用溯源）、Agent 编排、多模态漏斗降本 |
| **系统集成** | 对接客户现有系统、数据与权限边界；敏感数据本地模型、公开数据走云端 |
| **成本与指标** | 单次调用成本建模、调用上限与早停、评估口径（Recall@k / NDCG / DER / 忠实度） |

---

## 关于"可信"

这三个项目里我最看重的不是模型效果，是这几件事：

- **引用必须能落到页码**——RiskMind 的 58 条结论，每条都带 [1] p27 这样的锚点；
- **数字必须能在原文里找到**——对不上的结论会被改引、重写或丢弃，实测丢弃 9 条；
- **边界必须写出来**——每个 README 都有「已知边界与补齐路径」一节，包括"这个数字不可对标"。

工程记录也一并开源：三个仓库的 docs/bugfix.md 记的都是**程序不报错、结果却是错的**那类问题。

---

## 技术栈

**LLM 应用**：RAG · LangGraph · Agent · MCP · Prompt 工程 · 幻觉治理
**AI 工程**：FastAPI · llama.cpp · ONNX Runtime · 混合检索 · 评估体系
**后端**：Python · Java（Spring Boot / Cloud）· Redis · PostgreSQL · Docker
**音频 / CV**：CAM++ 声纹 · VAD · DER 评估 · 目标检测

---

## 联系

- GitHub：[@simonma-max](https://github.com/simonma-max)
- 邮箱：mic_mahe@hotmail.com
- 地点：上海 · 可出差、可驻场
