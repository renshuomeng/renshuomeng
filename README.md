# 任硕萌 (Shuomeng Ren)

南京理工大学 2025 级计算机技术硕士在读，本科毕业于河北工业大学物联网工程。

平时主要做 **AI Agent 应用开发、多智能体任务调度、RAG 评测** 以及 **测试开发 / 自动化工具链**，之前在经纬恒润做过汽车电子测试开发与 Python 自动化工具实习。

## 项目仓库

- **[CARE-Psy (`psych-ai-companion`)](https://github.com/renshuomeng/psych-ai-companion)**  
  React + TypeScript + FastAPI 全栈 AI 心理陪伴系统，做了多组件风险分流、BM25 + `bge-m3` 混合检索与 RRF 重排、多模态输入和真实 API 配对评测。（第八届全球校园人工智能算法精英大赛省级三等奖）
- **[AMR Rolling Repair (`amr-rolling-repair-showcase`)](https://github.com/renshuomeng/amr-rolling-repair-showcase)**  
  面向柔性制造多移动机器人（AMR）的动态任务规划与在线滚动修复实验记录，用确定性约束护栏处理插单与突发异常。
- **[poly-agent-harness](https://github.com/renshuomeng/poly-agent-harness)**  
  平时写代码和跑实验时自用的多模型编排脚手架：把 GPT / Gemini 路由重试、MCP 工具调用、`SKILL.md` 加载、双模型交叉 Review 和 Token/延迟日志串到一起。
- **[agent-runtime-eval](https://github.com/renshuomeng/agent-runtime-eval)**  
  轻量有状态 Agent 运行时与评测小框架，包含 SQLite Checkpoint 断点续跑、Schema/状态机护栏、BM25 + 向量混合检索以及配对 Bootstrap 评测。
- **[agent-qa-bench](https://github.com/renshuomeng/agent-qa-bench)**  
  接口与 LLM 应用测试工具集：支持从 OpenAPI 规范生成 Pytest 边界用例、模拟 429/超时/截断 JSON 做故障注入验证，并输出 CI 质量门禁报告。

## 常用技术栈

- **语言与后端**：Python（FastAPI / Asyncio / Pytest / Pandas）、C++、Shell、MySQL / SQLite、Redis、Docker
- **大模型与 Agent**：LangGraph / LangChain、MCP、混合 RAG（BM25 + Dense + Reranker）、Prompt 与评测流水线
- **测试与嵌入式**：Pytest、Playwright / Appium、JMeter、ADB / Linux 日志排错、ROS 2、树莓派

## 经历与荣誉

- **经纬恒润（天津）** · 测试开发实习生（2024.10 – 2025.01）
- 第八届全球校园人工智能算法精英大赛（AI+心理健康）省级三等奖（项目负责人）
- MICCAI 2026 CHIMERA-AGENT 多智能体竞赛终榜第五名
- 第十三届、十四届全国大学生数学竞赛河北省二等奖

Email: `13831994904@163.com`
