# ZIFeIYUuuuuuu

语言： [English](README.md) | **中文**

Applied AI / Agent Builder，专注把 LLM 工作流做成真正可用的产品：RAG 系统、Agent 工作台、结构化报告生成器和 AI 辅助开发工具。

我关注 AI 应用从 demo 走向可交付所需的工程细节：产品闭环、eval harness、trace 可观测性、部署、延迟、成本，以及模型或工具调用失败时的降级体验。

## 当前方向

- 使用 FastAPI、LangGraph、Next.js、PostgreSQL/PGVector、Redis 和 MCP 构建 Agent 应用。
- 交付带有可复现 demo、指标和部署说明的 AI 产品项目。
- 设计 RAG 命中率、Agent 成功率、报告生成耗时和单次运行成本的评估闭环。

## 代表项目

| 项目 | 定位 | 技术栈 | 证明材料 |
| --- | --- | --- | --- |
| [Super Agent](https://github.com/ZIFeIYUuuuuuu/super-agent) | 支持流式聊天、RAG、工具调用、MCP、审批和 trace 的 Agent 工作台。 | FastAPI, LangGraph, Next.js, PGVector, Redis | Eval harness、trace 截图、Docker 部署 |
| [InterviewPilot AI](https://github.com/ZIFeIYUuuuuuu/InterviewPilot-AI) | 从 JD/简历到模拟面试和评分报告的求职训练 Agent。 | FastAPI, Pydantic, vanilla JS | 端到端 demo、prompt contract、回归测试 |
| [Auto-Stata](https://github.com/ZIFeIYUuuuuuu/Auto-Stata) | 面向实证研究的 Excel -> Stata -> Word 报告自动化流水线。 | Python, DashScope/Qwen, PyStata, python-docx | 可复现报告流水线和样例输出 |
| [Programmer Voice Input](https://github.com/ZIFeIYUuuuuuu/programmer-voice-input) | 面向程序员写 prompt、issue、review 的桌面语音输入 HUD。 | Tauri, React, TypeScript, DashScope ASR | Release 构建、隐私说明、工作流 demo |
| [Selfsite](https://github.com/ZIFeIYUuuuuuu/selfsite) | 自托管作品集平台，包含前端、后端、代理和持久化。 | Next.js, FastAPI, PostgreSQL, Redis, Caddy | Compose 部署和服务拓扑 |

## 工程原则

- **指标优先：** AI demo 应该展示延迟、成功率、检索质量、运行耗时和成本。
- **Agent 可追踪：** 工具调用、审批、检索证据和最终答案都应可检查。
- **降级优先：** 外部模型、向量库或工具不可用时，demo 仍应保持可用。
- **可部署作品集：** 好项目应该能被其他工程师运行、评估并理解取舍。

## 联系

- GitHub: [github.com/ZIFeIYUuuuuuu](https://github.com/ZIFeIYUuuuuuu)
