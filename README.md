# MediX 多智能体医疗助手 · AI 产品作品集

> 一个**可运行**的多智能体（Multi-Agent）健康咨询应用：Skills-Agent 两层架构、ReAct 循环、智能路由（单 Agent / Swarm）、双层记忆与熵管理、Harness 约束与输出自动修复——全部真实实现，单文件、零部署、开箱即用。
>
> **🔗 在线体验（GitHub Pages）**：`https://ruijune15.github.io/medical-assistant/`
> **🧩 可点击原型（Axure 风格画布）**：`https://ruijune15.github.io/medical-assistant/prototype.html`

---

## ✨ 它能做什么

| 页面 | 能力 |
|---|---|
| 💬 咨询对话 | 真实多 Agent 协作：红旗症状 → 跳过追问直接就医警示；信息不足 → 主动追问（每会话 1 次）；复杂问题 → LeadAgent 拆解 + 多 Worker 并行（Swarm）→ 汇总 |
| 🩺 症状风险自查 | assess_risk 四级风险（低/中/高/紧急）+ 涉及身体系统识别 + 可溯源证据 |
| 📋 健康档案 | 字段级来源追踪（本人填写 / 对话提取），对话中自动提取病史与用药，仅存本机 |
| 🗂 历史与报告 | 短期记忆熵管理实时统计（去重 / 压缩）、跨会话相似案例检索（top3）、健康周报 |
| 📈 运营看板 | 真实使用数据：7 个 Skill 调用计数、路由分布、响应耗时、红旗拦截、约束修复次数 + 项目评测基线 |

## 🎬 快速体验（三条问题看懂三个机制）

| 你输入 | 触发机制 |
|---|---|
| `我有糖尿病，最近突然胸闷，是什么原因？` | **智能路由 → Swarm**：LeadAgent 拆解子任务，DiagnosticAgent（analyze_symptoms + assess_risk）与 ConsultationAgent（search_knowledge）并行执行后汇总 |
| `我头疼` → 追问后补充「疼了三天，跳痛，血压150/95」 | **追问机制**：三条件判定（症状类 / 缺动态信息 / 无法从画像推断），画像已有不算缺失，每会话最多 1 次 |
| `突然胸痛，喘不上气，出冷汗` | **红旗规则（硬约束）**：禁止追问，Harness 自动添加"立即就医"警示 |

更多入口：`高血压的ICD-10编码是什么`（disease_code）、`冠心病的最新诊疗指南要点`（clinical_guideline）。

## 🖼 界面速览

**多 Agent 协作（Swarm 并行 + ReAct 轨迹）**

![chat](screenshots/chat.png)

**运营与效果看板（真实使用数据 + 评测基线）**

![board](screenshots/board.png)

**症状风险自查（四级风险 + 证据溯源）**

![risk](screenshots/risk.png)

**首页（画像为空不强制，先价值后引导）**

![home](screenshots/home.png)

## 🏗 系统架构（与简历口径一致）

```
用户提问
   │
   ▼
SwarmCoordinator 智能路由 ── 红旗规则命中？──► 红旗快速通道（禁止追问）
   │ 判定复杂度                                    │
   ├─ 简单问题（单 Agent 快速通道）                 ▼
   │    └─► Worker Agent（ReAct：Think→Act→Observe，max 2 次工具调用）
   └─ 复杂问题（Swarm 模式）
        └─► LeadAgent 任务分解 → 多 Worker 并行（SharedContext 共享）→ LeadAgent 汇总
   │
   ▼
7 个原子 Skills：search_knowledge / assess_risk / analyze_symptoms
                / recommend_lifestyle / disease_code / clinical_guideline / deep_research
   │
   ▼
混合检索（向量路 + 关键词路 + RRF 融合 top3）──► 知识库（可扩充）
   │
   ▼
Harness 约束系统：YAML 显式定义边界 · 运行时软校验 · 输出自动修复（免责声明 / 就医警示）
   │
   ▼
双层记忆：短期（指纹去重 + 5 轮滑动窗口 + 早期压缩摘要）＋ 长期（会话总结持久化，top3 相似检索）
```

**评测口径（项目基线）**：智能路由准确率 88%→95%（500 条测试集）· 知识库检索准确率 87% · 多轮上下文理解 60%→92%（100 条多轮对话）· 医学专业盲评 4.5 vs 3.9（三维度盲评）。

## 🚀 运行

- **本地**：直接双击 `index.html`（无需安装任何依赖，离线可用，数据仅存浏览器 localStorage）；
- **接入真大模型（可选）**：应用内 `⚙ 设置` 填入 OpenAI 兼容接口（DeepSeek / Ollama / LM Studio 预设），Worker 回答即由大模型生成，RAG 检索、用户画像、记忆摘要自动注入提示词；调用失败自动回退本地引擎。

## 📁 目录结构

```
├── index.html      # 可运行应用（单文件，含全部引擎代码与知识库）
├── prototype.html  # 可点击原型画布（Axure 风格：7 页 + 流程图 + 产品标注）
└── screenshots/    # 界面截图
```

## 🔧 技术说明与取舍

- **单文件零部署**：检索用字符 bigram 向量 + 关键词双路 RRF 替代 Milvus，存储用 localStorage 替代 Redis/Mem0——机制同构、实现轻量化，便于演示；生产化只需替换检索与存储层；
- **渐进式披露**：本地引擎下全部能力离线可用；接入大模型仅改变"答案生成"环节，架构不变；
- **安全边界**：不构成医疗建议；红旗症状一律提示立即就医；画像注入提示词自带"可能过时、仅供背景参考"措辞；敏感信息仅存本机、不上传。

## 📄 License

仅供学习与求职作品集展示使用。
