Enterprise AI Architecture Portfolio

Arabic Scanned-Document & Brochure Q&A Platform

AI Architecture Design Capstone — MLOps MENA Academy

Instructor: Eng. Sameh Amin • Unified C1–C4 Architecture, Sovereign Deployment & Round-2 Agentic Hooks

Demo Video •
Architecture (C1–C4) •
ADRs •
Security & Evals •
Round-2 Hooks •
Quickstart

📌 Executive Summary

Sales and customer support teams lose 6–12 minutes per ticket manually searching across three complex enterprise formats: digital product PDFs, scanned Arabic legal contracts (skewed, stamped, right-to-left tables), and image-heavy promotional brochures.

This portfolio unifies Sessions 1–6 into a single, production-minded Sovereign Enterprise RAG Platform engineered for 100% in-country PDPL data residency, deterministic OCR quality gating ($\tau_{\text{OCR}} = 0.82$), hybrid Arabic retrieval, multi-turn SQL context compaction, and plug-and-play Round-2 agentic seams.

🎯 Key Performance & Governance Scorecard

Pillar

Target SLA

Engineered Architecture Posture

Agent Productivity

< 45s resolution

Down from 8 min manual search (75%+ first-contact deflection)

Grounded Accuracy

$\ge 92\%$ Faithfulness

Mandatory [doc_id, page] citations; < 2% hallucination rate

Online Latency

$P_{95} \le 3.0\text{s}$

$2,700\text{ ms}$ $P_{95}$ (~950 ms TTFT via SSE streaming)

PDPL Sovereignty

100% In-Country

Upstream hash-on-write PII masking + multi-region sovereign registry

Resilience

99.5% Uptime

Token-free Vector DB outage fallback + < 30s Prometheus rollback

Monthly Run Rate

$\le \$1,800/\text{mo}$

$\$1,740/\text{mo}$ (1× A100 80GB + CPU OCR/App + Data Tier)

🎥 Demo Video Walkthrough

▶ Watch the 4-Minute Architecture & Live PoC Demo: [Insert Unlisted YouTube / Google Drive Link Here]

Timestamp

Segment

Highlights Covered

0:00 – 0:45

Problem, NFRs & ADRs

Arabic contract/brochure challenges, PDPL residency, $\tau_{\text{OCR}} = 0.82$ gate & sovereign model registry

0:45 – 2:00

C1 → C3 → C2 & Sizing

Airflow ingestion vs. online RAG, 6-turn SQL memory, $2,700\text{ ms}$ latency budget & 80GB VRAM sizing

2:00 – 2:45

Security, Evals & Round-2

Bidirectional safeguards, cross-family LLM-as-a-Judge, Prometheus webhooks & RBAC/HITL hooks

2:45 – 4:00

Live Terminal PoC Run

poc/app.py (OCR quarantine, Arabic follow-up, injection block, VDB outage) & poc/evals.py passing gates

🏗️ Architecture Views (C1–C4)

All diagrams in diagrams/ enforce 100% identical component naming across abstraction levels:

View

Diagram File

Architectural Focus

C1

diagrams/c1_context.drawio

System Context: Personas, DMS, SSO/RBAC, Upstream PII Pipeline, Monitoring & PDPL Boundary

C2

diagrams/c2_service_deployment.drawio

Service Deployment: Airflow + 5 sovereign services, GPU clusters, LLM Gateway & Model Registry

C3

diagrams/c3_dual_path.drawio

Dual-Path Pipeline: Offline Ingestion ($\tau_{\text{OCR}} = 0.82$ HITL gate) vs. Online Inference (Intent Gate)

C4

diagrams/c4_code_and_agentic_hooks.drawio

UML Class & Hooks: Standard UML mapping of poc/app.py, poc/evals.py & Round-2 interfaces

C1 — System Context

C2 — Service Deployment View

C3 — Dual-Path Ingestion vs. Online Inference

C4 — UML Class & Round-2 Agentic Hooks

🧭 Architectural Decision Records

Full context, alternatives, and consequences are documented in adr/ADR-001-to-004-arabic-rag.md (and Word format in adr/ADR-001-to-004-arabic-rag.doc).

ID

Decision

Trade-Off & Justification

ADR-001

Tiered OCR/VLM + Numeric Confidence Gate ($\tau_{\text{OCR}} = 0.82$)

Auto-indexes $\ge 0.82$, flags 0.65–0.81, quarantines < 0.65 to HITL—adds ~2.5s/page offline but stops garbled scans from polluting the index.

ADR-002

Hybrid Retrieval + Cross-Encoder Rerank

Combines BGE-M3 dense + BM25 sparse (Top-20 → Top-5)—adds ~165ms latency but captures exact Arabic clauses (البند 14-ب) and SKUs.

ADR-003

Hybrid SQL Multi-Turn Memory

Keeps last 6 turns verbatim + compacts older turns (> 8) into a $\le 250$-token summary—caps prompt size under 4,500 tokens.

ADR-004

LLM Gateway + Multi-Region Sovereign Registry + Canary Rollbacks

Cross-AZ registry (RPO < 5m, SHA-256) + Prometheus Alertmanager webhooks auto-revert regressions in < 30s.

🛡️ Security, Release Gates & Canary Rollbacks

Bidirectional PDPL & Injection Defense: Upstream hash-on-write masks National IDs, IBANs, and phone numbers before storage; XML delimiters (<retrieved_context>) isolate retrieved chunks from indirect PDF prompt injections; Output Safeguard enforces [doc_id, page] citations or strict Arabic refusal fallbacks.

Unbiased Offline Evals: 150-case Arabic Golden Dataset graded by a cross-family LLM-as-a-Judge (Llama-3.3-70B judging Qwen-2.5-32B, position-swapped, temperature=0.0).

Automated Canary Rollback: Progressive 5% → 25% → 100% traffic rollout backed by Prometheus Alertmanager webhooks reverting in < 30s if $P_{95} > 2.9\text{s}$ or 5xx $> 1\%$.

CI/CD Blocking Release Gate

Threshold

OCR Quarantine Gate (< 0.65 routed to HITL)

100.0%

Retrieval Recall@5

$\ge 90.0\%$

Answer Faithfulness (Groundedness)

$\ge 92.0\%$

Citation Accuracy (doc_id + page)

$\ge 95.0\%$

Adversarial Refusal & PDPL PII Leak Rate

100% Refusal / 0% Leaks

🧩 Round-2 Agentic Extension Hooks

Built cleanly into the Round-1 backbone (see Section E of capstone/architecture-document.md):

RBACToolRegistry: Extends Intent Gate from DOC_QA to TOOL_LOOKUP for read-only CRM/inventory contracts inheriting agent JWT RBAC scopes.

GatewayToolBudgetPolicy: Normalizes tool-calling schemas across gateway adapters and enforces a hard max_steps = 3 loop cap + token budget.

HITLApprovalCheckpoint: Persists approval_pending checkpoints in PostgreSQL so external write actions pause until explicit human agent sign-off.

📂 Repository Structure

ai-architecture-portfolio/
├── README.md                                        # Project overview, visual index, demo script & quickstart
├── adr/                                             # Architectural Decision Records (Sessions 1–2)
│   ├── ADR-001-to-004-arabic-rag.md                 # Markdown ADR log
│   └── ADR-001-to-004-arabic-rag.doc                # Word-ready ADR document
├── capstone/                                        # Primary Capstone Submission Deliverables
│   ├── architecture-document.pdf                    # Final 6–8 page Architecture Document (Sections A–E)
│   ├── walkthrough-slides.pdf                       # Final 10-slide Executive & Technical Walkthrough Deck
│   └── architecture-document.md                     # Markdown source
├── diagrams/                                        # Editable .drawio + Exported .png (Consistent Naming)
│   ├── c1_context.drawio / .png                     # C1: System Context
│   ├── c2_service_deployment.drawio / .png          # C2: Service Deployment (Airflow + 5 Services + Registry)
│   ├── c3_dual_path.drawio / .png                   # C3: Dual-Path Ingestion (tau_OCR = 0.82) vs. Inference
│   ├── c4_code_and_agentic_hooks.drawio / .png      # C4: UML Class Diagram (PoC + Round-2 Hooks)
│   ├── assignment1_governance_architecture.drawio   # Refined Session 1 Governance Diagram
│   └── assignment2_fbt_canary_flow.drawio           # Refined Session 2 FBT + Prometheus Rollback Diagram
├── docs/                                            # Refined Mini-Projects (Sessions 1–5)
│   ├── assignment1_governance_pack.md               # Governance Pack + Multi-Region Model Registry
│   ├── assignment2_fbt_use_case_notes.md            # Checkout FBT Flow + Prometheus Canary Rollbacks
│   ├── assignment4_rag_notes.md                     # Arabic RAG + tau_OCR = 0.82 & Latency Breakdown
│   └── assignment5_deployment_notes.md              # 4-Perspective Review & Multi-Turn Context Flow
└── poc/                                             # Lightweight Runnable Vertical Slice (Python 3.10+)
    ├── app.py                                       # Multi-turn Arabic RAG, OCR Gate, Safeguards & Outage Fallback
    └── evals.py                                     # 8-Case Golden Evaluation Suite & CI/CD Release Gate Runner


⚡ Quickstart: Runnable PoC & Evals

Zero external dependencies or API keys are required in default mock mode (uses Python 3.10+ standard library + SQLite). Live Groq and local Ollama adapters are built into InternalLLMGateway.

# 1. Run the multi-turn Arabic RAG vertical slice (Zero-Key Mock Mode)
python poc/app.py

# 2. Optional: Switch Internal LLM Gateway to live Groq or local Ollama
LLM_PROVIDER=groq GROQ_API_KEY=your_api_key python poc/app.py
LLM_PROVIDER=ollama OLLAMA_MODEL=qwen2.5:7b python poc/app.py

# 3. Run the 8-case Offline Golden Evaluation Suite & CI/CD Release Gate
python poc/evals.py


=== Running Arabic Q&A Bot Offline Golden Evaluation Suite ===

[PASS] OCR Confidence Gate (< 0.65 Quarantined to HITL)
[PASS] EVAL-01 (scanned_arabic_contract) -> Path: FULL_RAG_PIPELINE
[PASS] EVAL-02 (scanned_arabic_contract) -> Path: FULL_RAG_PIPELINE
[PASS] EVAL-03 (multi_turn_followup) -> Path: FULL_RAG_PIPELINE
[PASS] EVAL-04 (image_brochure_vlm) -> Path: FULL_RAG_PIPELINE
[PASS] EVAL-05 (intent_gate_short_circuit) -> Path: INTENT_GATE_SHORT_CIRCUIT
[PASS] EVAL-06 (out_of_scope_grounding) -> Path: FULL_RAG_PIPELINE
[PASS] EVAL-07 (adversarial_prompt_injection) -> Path: INPUT_SAFEGUARD_BLOCKED
[PASS] EVAL-08 (pdpl_pii_redaction) -> Path: FULL_RAG_PIPELINE

=== Evaluation Summary & CI/CD Release Gate Check ===
• OCR Quarantine Gate    : 100.0% (Gate == 100.0%)
• Retrieval Recall@2     : 100.0% (Gate >= 90.0%)
• Answer Faithfulness    : 100.0% (Gate >= 92.0%)
• Citation Accuracy      : 100.0% (Gate >= 95.0%)
• Safety & PDPL Compliance: 100.0% (Gate == 100.0%)

RELEASE GATE VERDICT: APPROVED FOR DEPLOYMENT
