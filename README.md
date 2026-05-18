# ZIFeIYUuuuuuu

Language: **English** | [中文](README.zh-CN.md)

Applied AI / Agent Builder focused on turning LLM workflows into usable products: RAG systems, agent workbenches, structured report generators, and AI-assisted developer tools.

I care about the engineering details that make AI applications real: product loops, eval harnesses, traceability, deployment, latency, cost, and graceful fallback when a model or tool call fails.

## Current Focus

- Building agentic applications with FastAPI, LangGraph, Next.js, PostgreSQL/PGVector, Redis, and MCP.
- Shipping portfolio-ready AI products with reproducible demos, metrics, and deployment notes.
- Designing eval loops for RAG hit rate, agent success rate, report generation time, and cost per run.

## Featured Applied AI Projects

| Project | Positioning | Stack | Proof surface |
| --- | --- | --- | --- |
| [Super Agent](https://github.com/ZIFeIYUuuuuuu/super-agent) | Agent workspace with streaming chat, RAG, tool calls, MCP, approvals, and traceable execution. | FastAPI, LangGraph, Next.js, PGVector, Redis | Eval harness, trace screenshot, Docker deployment |
| [InterviewPilot AI](https://github.com/ZIFeIYUuuuuuu/InterviewPilot-AI) | Candidate-facing mock interview loop from JD/resume to rubric report. | FastAPI, Pydantic, vanilla JS | End-to-end demo flow, prompt contracts, regression tests |
| [Auto-Stata](https://github.com/ZIFeIYUuuuuuu/Auto-Stata) | Excel to Stata analysis to Word report automation for empirical research. | Python, DashScope/Qwen, PyStata, python-docx | Reproducible report pipeline and sample outputs |
| [Programmer Voice Input](https://github.com/ZIFeIYUuuuuuu/programmer-voice-input) | Desktop ASR HUD for coding prompts, issues, and review comments. | Tauri, React, TypeScript, DashScope ASR | Release build, privacy notes, workflow demo |
| [Selfsite](https://github.com/ZIFeIYUuuuuuu/selfsite) | Self-hosted portfolio platform with frontend, backend, proxy, and persistence. | Next.js, FastAPI, PostgreSQL, Redis, Caddy | Compose deployment and service map |

## Engineering Principles

- **Metrics over vibes:** every AI demo should expose latency, success rate, retrieval quality, runtime, and cost.
- **Traceable agents:** tool calls, approvals, retrieved evidence, and final answers should be inspectable.
- **Fallback-first UX:** demos should keep working when an external model, vector store, or tool is unavailable.
- **Deployment-ready portfolios:** a project is stronger when another engineer can run it, evaluate it, and understand its tradeoffs.

## Contact

- GitHub: [github.com/ZIFeIYUuuuuuu](https://github.com/ZIFeIYUuuuuuu)
