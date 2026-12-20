<h1>Izaak Dias</h1>

<p><b>Machine Learning Engineer · I build ML and LLM systems that survive production.</b><br>
Lead engineer at Leaf.app, a real-time mobility platform doing ~20k rides a day. Rio de Janeiro → relocating to London.</p>

<p>
<a href="https://izaakdias.github.io"><img src="https://img.shields.io/badge/Portfolio-izaakdias.github.io-5ef0c0?style=flat-square&labelColor=0a0c0f"></a>
<a href="https://linkedin.com/in/izaakdias"><img src="https://img.shields.io/badge/LinkedIn-izaakdias-7aa8ff?style=flat-square&labelColor=0a0c0f"></a>
<a href="mailto:izaakdias@icloud.com"><img src="https://img.shields.io/badge/Email-izaakdias@icloud.com-e8edf2?style=flat-square&labelColor=0a0c0f"></a>
<a href="https://dodomeki.pro"><img src="https://img.shields.io/badge/Product-dodomeki.pro-ffcf6e?style=flat-square&labelColor=0a0c0f"></a>
</p>

## In production at Leaf.app

All figures measured in production, comparing the 90 days before each launch with the 90 days after.

| System | What I built | Result |
|---|---|---|
| **LLM support agent** | LangGraph RAG over versioned playbooks, classifier in front, guardrails, human approval, audit/replay | **~75%** of tickets (~9k/month) resolved with no human · ≤30 s first response |
| **DeepETA** | Self-attention Transformer replacing a graph-based ETA | **≥5%** lower pickup-ETA MAE, no p95 regression |
| **Demand & pricing** | H3 demand forecasting driving dynamic pricing | **≥15%** lower WAPE · +3 pp fulfilment · −5% cancellations |
| **Fraud** | Fake-GPS detection with human review before action | **~90%** precision on high-confidence alerts |
| **Platform** | Migration off a white-label vendor; caching and query work | **−30%** infra spend · −45% API latency · +60% deploy efficiency |

## Open source, with honest results

| Project | What it shows | Headline |
|---|---|---|
| [**mobility-ml-platform**](https://github.com/izaakdias/mobility-ml-platform) | End-to-end ML platform on 14M NYC taxi trips: forecasting, Transformer ETA, MLflow promotion gate, drift monitoring | WAPE **18.2%** vs 34.8% baseline · the Transformer lost, and the README says why |
| [**pix-fraud-detection**](https://github.com/izaakdias/pix-fraud-detection) | Real-time Pix fraud: ring simulator, point-in-time features, late labels, decisions priced in R$ | PR-AUC **0.86** vs 0.07 rules · **74%** of loss prevented · 1 ms p99 |
| [**llm-gateway-k8s**](https://github.com/izaakdias/llm-gateway-k8s) | Self-hosted LLM gateway as a Helm chart: personal data stays on the local model, fallback when the provider fails, cost and Langfuse traces; tested on kind in CI | **0** requests with personal data sent to the hosted model in a 260-request load test · fallback **4.7 → 0.03 s** |
| [**tlc-rules-rag**](https://github.com/izaakdias/tlc-rules-rag) | Fully local RAG that cites the exact rule or abstains, evaluated with no LLM judge | Facts stated **9% → 58%** · MRR@10 0.52 → 0.70 · 100% abstention out of scope |
| [**nanodesk**](https://github.com/izaakdias/nanodesk) | Agent built to be safe near a live system: policy in code, customer approval, idempotent tools, MCP; eval gate in CI on a local Qwen model | **0 unsafe actions** in every run · held-out cases **62% → 75%** after fixing what the first run found |
| [**woovi-mcp-server**](https://github.com/izaakdias/woovi-mcp-server) | MCP server giving assistants typed, safe access to a Pix payments API | 15 tools · resources · prompts · demo mode |
| [**guarded-support-orchestrator**](https://github.com/izaakdias/guarded-support-orchestrator) | Guardrails for support agents, tested on held-out tickets: found and fixed a fail-open bug in its own policy gate | Critical cases held for review **36% → 73%** · 0 replies without approval |
| [**dodomeki-core**](https://github.com/izaakdias/dodomeki-core) | ML infrastructure for SaaS: control plane, promotion gates, SageMaker-compatible inference, SDKs | 93 tests |

## Stack

**LLM & agents** · RAG, hybrid search, reranking, LangChain, LangGraph, MCP, LiteLLM, guardrails, LLM evaluation, Claude & OpenAI APIs, Bedrock<br>
**ML** · PyTorch, LightGBM, XGBoost, scikit-learn, Transformers, LoRA, forecasting, fraud, H3<br>
**MLOps** · MLflow, Docker, Kubernetes, Helm, llama.cpp, Terraform, GitHub Actions, SageMaker, Prometheus, Grafana, OpenTelemetry, Langfuse<br>
**Engineering** · Python, SQL, FastAPI, TypeScript, Node.js, React, PostgreSQL, Redis, AWS, C++20
