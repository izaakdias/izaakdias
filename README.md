# Hi, I'm Izaak

### Machine Learning Engineer | Applied ML · MLOps · LLM Systems

I started my career in tax and finance, then moved into software. In 2019, I worked with IBM at Globo on automating fiscal invoice records and processing. From 2019 to 2021, I built software and mobile apps independently.

## My work at Leaf.app

**Backend Engineering · 2021–2023**  
I migrated Leaf's infrastructure from a white-label product to a self-hosted platform, reducing costs per ride and giving the team more control over the product.

**Applied Machine Learning & AI · 2023–present**  
I build and train models for mobility use cases, combining traditional machine learning, deep learning, and LLM-based workflows:

- Demand forecasting and dynamic pricing
- Batch matching
- DeepETA: Transformer-based ETA prediction with self-attention
- GPS-spoofing fraud detection
- NLP-based support ticket classification and RAG workflows with LangChain and LangGraph

## A product I built

**Dodomeki Core** is my own MLaaS product on AWS, focused on model training, evaluation, versioning, and deployment.

## Featured projects

### [mobility-ml-platform](https://github.com/izaakdias/mobility-ml-platform)

End-to-end ML platform for urban mobility, trained on **14M real NYC taxi trips**: data validation, next-hour demand forecasting, Transformer-based ETA, real-time serving, drift monitoring and alerting, reproducible with one command.

| | Result (held-out month, Dec 2024) |
|---|---|
| Demand per zone, next hour | WAPE **18.2%** vs 34.8% seasonal baseline · calibrated 80% band (80.4% coverage) |
| ETA | MAE **4.56 min** vs 5.11 historical baseline · LightGBM vs DeepETA-style Transformer, with ablation |
| Monitoring | Replayed live traffic; an injected demand surge is caught by PSI drift and live-MAE alerts |

LightGBM · PyTorch · MLflow registry with promotion gate · FastAPI · Redis online feature store · H3 · Prometheus · Grafana · Docker · GitHub Actions

### [tlc-rules-rag](https://github.com/izaakdias/tlc-rules-rag)

Fully local RAG assistant over the **NYC TLC rule book** (586 rules, 250k words): answers with citations to the exact rule, or abstains. Qwen2.5-3B on a laptop via llama.cpp, no API key. Evaluated on 86 hand-built questions without an LLM judge.

| | Result |
|---|---|
| Answers | Facts stated **9% → 59%** (closed-book vs. reranked RAG) · NLI faithfulness 79% |
| Retrieval | MRR@10 **0.52 → 0.70** (BM25 vs. dense + cross-encoder rerank) |
| Abstention | **100%** on out-of-scope questions with a cross-validated evidence gate |
| Metric checks | Gold facts machine-verified against the rules · faithfulness validated by corrupting answers |

llama.cpp · LangGraph · sentence-transformers · DeBERTa NLI · FastAPI · GitHub Actions

## Other projects

- [C++ ML portfolio](https://github.com/izaakdias/cpp-ml-portfolio): ten C++20 projects with ONNX Runtime serving, LibTorch training and Android JNI
- [ML design patterns](https://github.com/izaakdias/ml-design-patterns-projects): eight end-to-end projects applying ML design patterns across the model lifecycle

## Tools

Python · scikit-learn · PyTorch · LightGBM · XGBoost · TensorFlow · Keras · LangChain · LangGraph · MLflow · FastAPI · Redis · Docker · AWS
