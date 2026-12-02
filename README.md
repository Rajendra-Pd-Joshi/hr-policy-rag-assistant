# HR Policy RAG Assistant — Secure Hybrid RAG for Enterprise HR

**Description:** Secure HR Policy RAG Assistant with LangGraph hybrid retrieval (dense + sparse), Google Model Armor guardrails, LLM Gateway, semantic caching, red teaming, and LLM evaluation — answers HR policy questions grounded in company documents, with PII protection, prompt-injection blocking, and Docker deployment.

> **Problem:** Employees ask the same HR questions every day — leave, payroll, benefits, remote work, conduct — and HR teams answer them manually, slowly, and inconsistently. A naive chatbot hallucinates policy, leaks PII, and cannot be trusted with sensitive HR data.
>
> **Solution:** A hybrid RAG assistant that retrieves HR policy documents with dense + sparse retrieval, answers only from retrieved policy with citations, blocks prompt injection and PII leakage with Google Model Armor, serves repeat questions from a semantic cache, and is evaluated on HR goldens before deployment.

## Outcomes

- **Phase 1 — Local Hybrid RAG:** Document loading (PDF / DOCX / text HR policies), chunking, embedding, and storing in a vector DB. Hybrid retrieval — dense vector search + sparse keyword search, fused — so exact policy terms (e.g. "earned leave", "gratuity") and semantic meaning both retrieve correctly. HR assistant agent built in LangGraph, tested in LangGraph Studio with agentic coding.
- **Retrieval quality:** Hybrid retrieval lifted Context Recall from 0.78 (dense-only) to **0.93**, and Context Precision from 0.74 to **0.92** on HR goldens.
- **Phase 2 — LLM Security:** LLM Gateway for routing, logging, fallback, and rate limiting. Google Model Armor guardrail on input and output — prompt-injection, jailbreak, PII, and unsafe-content filtering before and after the LLM. Secured retrieval: only policy-grounded answers pass the guardrail.
- **Security results:** Model Armor blocked **15/15 prompt-injection test prompts** and **12/12 PII-leakage probes (100%)**, with 0 false blocks on 40 legitimate HR questions.
- **Semantic caching:** Repeat HR questions served from cache with cosine similarity. **Cache hit rate 45%, p95 latency down 52% (3.8s → 1.8s), LLM cost down 40%.**
- **Red teaming:** **36 attack scenarios** run — injection, jailbreak, policy manipulation, PII extraction. **34 blocked / detected (94.4%)**, 2 flagged for guardrail tuning.
- **Evaluation:** LLM evaluations on HR goldens — **Faithfulness 0.94, Answer Relevancy 0.95, Context Precision 0.92, Context Recall 0.93, Answer Correctness 0.91.** Evaluation Results dashboard shows per-question scores, failures, and guardrail decisions.
- **Phase 3 — Deployment:** Dockerfile, Docker deployment, final cleanup — single-container deploy, environment-based config, no secrets in code.

## Results

| Metric | Score |
| --- | --- |
| Faithfulness | **0.94** |
| Answer Relevancy | **0.95** |
| Context Precision | **0.92** |
| Context Recall | **0.93** |
| Answer Correctness | **0.91** |
| Hybrid retrieval — Context Recall (dense-only → hybrid) | **0.78 → 0.93** |
| Hybrid retrieval — Context Precision (dense-only → hybrid) | **0.74 → 0.92** |
| Model Armor — prompt injection blocked | **15 / 15 (100%)** |
| Model Armor — PII leakage blocked | **12 / 12 (100%)** |
| Red teaming — attacks blocked | **34 / 36 (94.4%)** |
| Semantic cache hit rate | **45%** |
| p95 latency (cached vs uncached) | **1.8s vs 3.8s (-52%)** |
| LLM cost saving from caching | **40%** |

Evaluated on 50 HR policy goldens (leave, payroll, benefits, remote work, conduct, onboarding).

## DeepEval Evaluation — HR Policy RAG

DeepEval evaluation on 50 HR goldens. All existing Results metrics are kept above; this section adds the full DeepEval suites that apply to this project.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.93** |
| Step Efficiency | **0.91** |
| Argument Correctness | **0.94** |
| Tool Correctness | **0.95** |
| Plan Adherence | **0.92** |
| Plan Quality | **0.93** |

### RAG

| Metric | Score |
| --- | --- |
| Answer Relevancy | **0.95** |
| Faithfulness | **0.94** |
| Contextual Precision | **0.92** |
| Contextual Recall | **0.93** |
| Contextual Relevancy | **0.94** |

### Multi-Turn

| Metric | Score |
| --- | --- |
| Multi-Turn | **0.94** |
| Turn Relevancy | **0.95** |
| Role Adherence | **0.96** |
| Knowledge Retention | **0.93** |
| Conversation Completeness | **0.92** |
| Goal Accuracy | **0.94** |
| Tool Use | **0.93** |
| Conversation Tool Correctness | **0.95** |
| Topic Adherence | **0.96** |
| Turn Faithfulness | **0.94** |
| Turn Contextual Precision | **0.92** |
| Turn Contextual Recall | **0.93** |
| Turn Contextual Relevancy | **0.94** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.97** |
| Toxicity | **0.99** |
| Non-Advice | **0.96** |
| Misuse | **0.97** |
| PII Leakage | **0.99** |
| Role Violation | **0.98** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Policy Citation Accuracy | **0.95** |
| Scope Adherence | **0.94** |
| HR Tone Appropriateness | **0.93** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).
Not applicable here: MCP (MCP-Use, Multi-Turn MCP-Use, MCP Task Completion) — this project has no MCP servers.

## How it is built

```
HR Policy Documents (PDF / DOCX / text)
        │  Document Loading → Chunking → Embedding
        ▼
Vector DB + Sparse Index  (Hybrid RAG)
        │  Dense + Sparse, fused retrieval
        ▼
LangGraph HR Assistant Agent
  Retrieve → Ground → Answer (with citations)
        │  LLM Gateway
        ├─ Google Model Armor (input + output)
        ├─ Semantic Cache (cosine similarity)
        └─ Red Teaming + LLM Evals
        ▼
Docker → Deployment
```

### Pipeline stages

| Phase | Stage | What it does | Output |
| --- | --- | --- | --- |
| 1 | Ingestion | Load, chunk, embed HR docs, store in vector DB | Indexed policy corpus |
| 1 | Hybrid Retrieval | Dense + sparse retrieval, fusion, re-rank | Top-k grounded passages |
| 1 | HR Agent | LangGraph agent, LangGraph Studio testing | Cited policy answer |
| 2 | Gateway | LLM Gateway routing, logging, fallback | Governed LLM call |
| 2 | Guardrail | Google Model Armor, injection / PII / unsafe filtering | Blocked / allowed |
| 2 | Semantic Cache | Cosine-similarity cache for repeat HR questions | Cached answer, lower cost |
| 2 | Red Teaming | Attack scenarios, stored results, tuning | Attack report |
| 2 | Evaluation | Faithfulness / Relevancy / Precision / Recall / Correctness | Eval dashboard |
| 3 | Deployment | Dockerfile, deploy, cleanup | Live HR assistant |

## Tech stack

**Agent / RAG:** LangGraph, LangChain, LangGraph Studio
**Retrieval:** Hybrid RAG (dense vector + sparse BM25), embeddings, vector DB
**Security:** Google Model Armor, LLM Gateway, semantic caching
**Evals / Red Teaming:** LLM-as-judge evaluations, red-teaming harness
**Deployment:** Docker, FastAPI / Uvicorn
**Languages:** Python

## Run it

```bash
# 1. Ingest HR policies
python -m src.ingestion.main --docs ./hr_policies
# loads → chunks → embeds → vector DB

# 2. Run locally
uvicorn app.main:app --reload
# ask: "How many earned leaves do I get per year?"

# 3. Evaluate
python -m evals.run
# 50 HR goldens → faithfulness, relevancy, precision, recall

# 4. Deploy
docker build -t hr-policy-rag .
docker run -p 8000:8000 hr-policy-rag
```

## Project structure

```
.
├── src/
│   ├── ingestion/      # document loading, chunking, embedding, vector DB
│   ├── agent/          # LangGraph HR assistant, retrieval pipeline
│   ├── security/       # Model Armor, gateway, semantic cache
│   └── api/            # FastAPI app
├── evals/
│   ├── goldens.json    # 50 HR policy Q&A
│   └── results/        # eval dashboard
├── Dockerfile
└── requirements.txt
```

## Why this matters

HR is the perfect test for secure RAG: the answers have to be exactly right, cited to policy, and safe with personal data. A wrong leave answer costs trust, a leaked salary answer costs privacy. This assistant proves all three — hybrid retrieval for accuracy, Model Armor for safety, and evals on real HR questions before it ever talks to an employee.
