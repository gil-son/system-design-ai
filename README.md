# System Design for AI/ML

A personal study and portfolio repo for System Design applied to ML, GenAI, and Agentic systems — built to prepare for ML Engineer / AI Engineer / GenAI Engineer interviews.

**Author:** Gilson Vieira de Souza — Machine Learning Engineer (GenAI & AI Engineering)
**Companion repo:** [`language-ai-engineering-lab`](#) — conceptual/learning notebooks live there; this repo is applied design + interview prep.

---

## Why this structure

Most "system design" prep treats every topic as equally weighted. This roadmap instead follows a deliberate progression:

```
Software System Design → ML System Design → GenAI System Design → Agentic System Design
```

Each phase builds on the last, and maps directly onto real experience (Spring Boot/Kafka/Terraform → SageMaker/MLflow → LangChain/RAG → LangGraph/MCP), so studying doubles as articulating what I already do in production.

Every completed case follows the same 15-point structure (see [`_templates/design-doc-template.md`](_templates/design-doc-template.md)), so depth is comparable across topics and the format becomes second nature under interview pressure.

---

## Progress tracker

This repository is one journey: start with how software systems scale, then add learning, generation, and finally autonomous action. Each phase builds on the one before it.

```mermaid
flowchart LR
    START(["Start<br/>Production experience"]):::edge
    P1["Phase 1<br/><b>Fundamentals</b><br/>How do systems scale?"]:::p1
    P2["Phase 2<br/><b>ML Systems</b><br/>How do systems learn?"]:::p2
    P3["Phase 3<br/><b>GenAI Systems</b><br/>How do systems generate?"]:::p3
    P4["Phase 4<br/><b>Agentic Systems</b><br/>How do systems act?"]:::p4
    GOAL(["Goal<br/>Design AI systems<br/>end to end"]):::edge
    START ==> P1 ==> P2 ==> P3 ==> P4 ==> GOAL
    classDef p1 fill:#2563eb,stroke:#1e3a8a,stroke-width:2px,color:#ffffff
    classDef p2 fill:#0d9488,stroke:#134e4a,stroke-width:2px,color:#ffffff
    classDef p3 fill:#7c3aed,stroke:#4c1d95,stroke-width:2px,color:#ffffff
    classDef p4 fill:#db2777,stroke:#831843,stroke-width:2px,color:#ffffff
    classDef edge fill:#0f172a,stroke:#64748b,stroke-width:2px,color:#ffffff
```

The maps below break each phase into its topics and cases. Use the checklists to track your own progress if you wish.

### Phase 1 — Fundamentals (refresher, not deep study)

```mermaid
flowchart LR
    P(["Phase 1<br/>Fundamentals"]):::p1
    P ==> A["<b>Core properties</b><br/>Scalability, availability, reliability, CAP"]:::step
    A --> B["<b>Building blocks</b><br/>Load balancing, caching, queues, API design"]:::step
    B --> C["<b>Architecture patterns</b><br/>CQRS, Saga, circuit breaker, rate limiting"]:::step
    C ==> N(["Next: Phase 2"]):::p1
    classDef p1 fill:#2563eb,stroke:#1e3a8a,stroke-width:2px,color:#ffffff
    classDef step fill:#dbeafe,stroke:#2563eb,stroke-width:1px,color:#1e3a8a
```

- [ ] Scalability, availability, reliability, CAP theorem
- [ ] Load balancing, caching, queues, API design
- [ ] Architecture patterns: CQRS, Saga, circuit breaker, rate limiting

### Phase 2 — ML System Design

```mermaid
flowchart LR
    P(["Phase 2<br/>ML Systems"]):::p2
    P ==> A["<b>ML lifecycle</b><br/>Ingestion → features → training → serving"]:::step
    A --> B["<b>Inference</b><br/>Batch vs. online"]:::step
    B --> C["<b>Keeping models healthy</b><br/>Drift, retraining, A/B, canary, shadow"]:::step
    C --> K1["<b>Case</b><br/>Fraud detection"]:::step
    C --> K2["<b>Case</b><br/>Recommendation system"]:::step
    C --> K3["<b>Case</b><br/>ML inference platform"]:::step
    K1 --> S1["<b>Cloud solutions</b><br/>Fraud detection"]:::step
    S1 & K2 & K3 ==> N(["Next: Phase 3"]):::p2
    classDef p2 fill:#0d9488,stroke:#134e4a,stroke-width:2px,color:#ffffff
    classDef step fill:#ccfbf1,stroke:#0d9488,stroke-width:1px,color:#134e4a
```

- [ ] ML lifecycle: ingestion → feature store → training → serving → monitoring
- [ ] Batch vs. online inference
- [ ] Data/concept drift, retraining, A/B & canary/shadow deployment
- **Cases:**
  - [ ] [`fraud-detection.md`](02-ml-system-design/cases/fraud-detection.md)
  - [ ] `recommendation-system.md`
  - [ ] `ml-inference-platform.md`
- **Cloud solutions (implementations of a case on a cloud provider):**
  - [ ] [Cloud solutions: fraud detection](02-ml-system-design/solutions/)

### Phase 3 — GenAI System Design

```mermaid
flowchart LR
    P(["Phase 3<br/>GenAI Systems"]):::p3
    P ==> A["<b>LLM serving</b><br/>Routing, prompts, context, token budgets"]:::step
    A --> B["<b>RAG</b><br/>Embeddings, chunking, retrieval, reranking"]:::step
    B --> C["<b>Quality and cost</b><br/>Evaluation, guardrails, latency"]:::step
    C --> K1["<b>Case</b><br/>RAG for millions of users"]:::step
    C --> K2["<b>Case</b><br/>Enterprise AI assistant"]:::step
    C --> K3["<b>Case</b><br/>LLM evaluation platform"]:::step
    K1 & K2 & K3 ==> N(["Next: Phase 4"]):::p3
    classDef p3 fill:#7c3aed,stroke:#4c1d95,stroke-width:2px,color:#ffffff
    classDef step fill:#ede9fe,stroke:#7c3aed,stroke-width:1px,color:#4c1d95
```

- [ ] LLM serving, routing, prompt & context management, token budgeting
- [ ] RAG: embeddings, chunking, retrieval, reranking, hybrid search
- [ ] Evaluation, hallucination mitigation, guardrails, cost/latency optimization
- **Cases:**
  - [ ] `rag-for-millions-users.md`
  - [ ] `enterprise-ai-assistant.md`
  - [ ] `llm-evaluation-platform.md`

### Phase 4 — Agentic System Design

```mermaid
flowchart LR
    P(["Phase 4<br/>Agentic Systems"]):::p4
    P ==> A["<b>Single agent</b><br/>Tool calling, ReAct, memory"]:::step
    A --> B["<b>Many agents</b><br/>Orchestration, MCP, human-in-the-loop"]:::step
    B --> C["<b>Running in production</b><br/>Evaluation, tracing, failure recovery, cost"]:::step
    C --> K1["<b>Case</b><br/>Multi-agent support"]:::step
    C --> K2["<b>Case</b><br/>MCP enterprise platform"]:::step
    K1 & K2 ==> N(["Goal"]):::p4
    classDef p4 fill:#db2777,stroke:#831843,stroke-width:2px,color:#ffffff
    classDef step fill:#fce7f3,stroke:#db2777,stroke-width:1px,color:#831843
```

- [ ] Agent architecture, tool calling, ReAct, memory (short/long-term)
- [ ] Multi-agent orchestration, human-in-the-loop, MCP, tool registry
- [ ] Agent evaluation, tracing, failure recovery, cost/latency control
- **Cases:**
  - [ ] `multi-agent-customer-support.md`
  - [ ] `mcp-enterprise-agent-platform.md`

---

## Repo structure

```
system-design-ai/
│
├── README.md
├── 01-fundamentals/
│   └── notes.md
├── 02-ml-system-design/
│   ├── notes.md
│   ├── cases/              ← provider-agnostic designs
│   └── solutions/          ← concrete implementations of a case, per cloud provider
│       ├── aws/
│       └── azure/
├── 03-genai-system-design/
│   ├── notes.md
│   └── cases/
├── 04-agentic-system-design/
│   ├── notes.md
│   └── cases/
├── _templates/
│   └── design-doc-template.md
└── diagrams/
```

- **`notes.md`** per phase — condensed reference notes, not a folder-per-concept. Searchable, not sprawling.
- **`cases/`** — completed design docs, provider-agnostic. This is the portfolio: what a recruiter or interviewer would actually open.
- **`solutions/<provider>/`** — concrete implementation of a case using a specific cloud's services (e.g. `solutions/aws/fraud-detection-solution.md`). Keeps abstract design reasoning separate from vendor-specific tool choices, and lets the same case be re-solved on multiple clouds.
- **`_templates/`** — one reusable design doc template, applied consistently to every case.
- **`diagrams/`** — architecture diagrams referenced by relative path from cases, centralized so formats stay consistent.

## How to use this repo

1. Pick a case from an unstarted phase.
2. Copy `_templates/design-doc-template.md` into the phase's `cases/` folder, rename it.
3. Fill it out end-to-end — no skipping sections, even weak ones. Weak sections reveal what to study next.
4. Check it off above.
