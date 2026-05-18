# ZIFeIYUuuuuuu

## 中文

Applied AI / Agent Builder，专注把 LLM 工作流做成真正可用的产品：RAG 系统、Agent 工作台、结构化报告生成器和 AI 辅助开发工具。

我关注 AI 应用从 demo 走向可交付所需的工程细节：产品闭环、eval harness、trace 可观测性、部署、延迟、成本，以及模型或工具调用失败时的降级体验。

## English

Applied AI / Agent Builder focused on turning LLM workflows into usable products: RAG systems, agent workbenches, structured report generators, and AI-assisted developer tools.

I care about the engineering details that make AI applications real: product loops, eval harnesses, traceability, deployment, latency, cost, and graceful fallback when a model or tool call fails.

## 当前方向 / Current Focus

| 中文 | English |
| --- | --- |
| 使用 FastAPI、LangGraph、Next.js、PostgreSQL/PGVector、Redis 和 MCP 构建 Agent 应用。 | Building agentic applications with FastAPI, LangGraph, Next.js, PostgreSQL/PGVector, Redis, and MCP. |
| 交付带有可复现 demo、指标和部署说明的 AI 产品项目。 | Shipping portfolio-ready AI products with reproducible demos, metrics, and deployment notes. |
| 设计 RAG 命中率、Agent 成功率、报告生成耗时和单次运行成本的评估闭环。 | Designing eval loops for RAG hit rate, agent success rate, report generation time, and cost per run. |

## 代表项目 / Featured Applied AI Projects

| Project | 中文定位 | English positioning | Stack | Proof surface |
| --- | --- | --- | --- | --- |
| [Super Agent](https://github.com/ZIFeIYUuuuuuu/super-agent) | 支持流式聊天、RAG、工具调用、MCP、审批和 trace 的 Agent 工作台。 | Agent workspace with streaming chat, RAG, tool calls, MCP, approvals, and traceable execution. | FastAPI, LangGraph, Next.js, PGVector, Redis | Eval harness, trace screenshot, Docker deployment |
| [InterviewPilot AI](https://github.com/ZIFeIYUuuuuuu/InterviewPilot-AI) | 从 JD/简历到模拟面试和评分报告的求职训练 Agent。 | Candidate-facing mock interview agent loop from JD/resume to rubric report. | FastAPI, Pydantic, vanilla JS | End-to-end demo flow, prompt contracts, regression tests |
| [Auto-Stata](https://github.com/ZIFeIYUuuuuuu/Auto-Stata) | 面向实证研究的 Excel -> Stata -> Word 报告自动化流水线。 | Excel to Stata analysis to Word report automation for empirical research. | Python, DashScope/Qwen, PyStata, python-docx | Reproducible report pipeline and sample outputs |
| [Programmer Voice Input](https://github.com/ZIFeIYUuuuuuu/programmer-voice-input) | 面向程序员写 prompt、issue、review 的桌面语音输入 HUD。 | Low-friction desktop ASR HUD for coding prompts, issues, and reviews. | Tauri, React, TypeScript, DashScope ASR | Release build, privacy notes, workflow demo |
| [Selfsite](https://github.com/ZIFeIYUuuuuuu/selfsite) | 自托管作品集平台，包含前端、后端、代理和持久化。 | Self-hosted portfolio platform with frontend, backend, proxy, and persistence. | Next.js, FastAPI, PostgreSQL, Redis, Caddy | Compose deployment and service map |

## 工程原则 / Engineering Principles

| 中文 | English |
| --- | --- |
| **指标优先：** AI demo 应该展示延迟、成功率、检索质量、运行耗时和成本。 | **Metrics over vibes:** every AI demo should expose latency, success rate, retrieval quality, runtime, and cost. |
| **Agent 可追踪：** 工具调用、审批、检索证据和最终答案都应可检查。 | **Traceable agents:** tool calls, approvals, retrieved evidence, and final answers should be inspectable. |
| **降级优先：** 外部模型、向量库或工具不可用时，demo 仍应保持可用。 | **Fallback-first UX:** demos should keep working when an external model, vector store, or tool is unavailable. |
| **可部署作品集：** 好项目应该能被其他工程师运行、评估并理解取舍。 | **Deployment-ready portfolios:** a project is stronger when another engineer can run it, evaluate it, and understand its tradeoffs. |

## Contact

- GitHub: [github.com/ZIFeIYUuuuuuu](https://github.com/ZIFeIYUuuuuuu)
