# Enterprise AI Architecture Portfolio

## Arabic Scanned-Document and Brochure Q&A Platform

An AI architecture capstone for the **MLOps MENA Academy** by **Eng. Sameh Amin**. The portfolio brings together architecture work from Sessions 1–6 for a sovereign, Arabic-first document question-answering platform.

> **Scope note:** The architecture describes production-oriented goals. The runnable Python proof of concept (PoC) is a lightweight demonstration using sample data and simulated OCR/retrieval components; it is not a production deployment or a measurement of the service-level targets below.

## Contents

- [Overview](#overview)
- [Architecture views](#architecture-views)
- [Design decisions](#design-decisions)
- [Security and release gates](#security-and-release-gates)
- [Round-2 agentic extension points](#round-2-agentic-extension-points)
- [Run the proof of concept](#run-the-proof-of-concept)
- [Demo video: what to show](#demo-video-what-to-show)
- [Repository map](#repository-map)

## Overview

Sales and customer-support teams may spend 6–12 minutes per ticket searching across digital product PDFs, scanned Arabic contracts, and image-heavy brochures. The proposed platform combines document ingestion, OCR quality review, Arabic retrieval, grounded answers, citations, and operational safeguards in one architecture.

### Architecture goals

| Area | Target or design |
| --- | --- |
| Data residency | 100% in-country processing and storage for PDPL alignment |
| OCR quality | Auto-approve at confidence `≥ 0.82`; route scores `0.65–0.81` for verification; quarantine scores `< 0.65` for human review |
| Answer grounding | At least 92% faithfulness, with document and page citations |
| Online latency | `P95 ≤ 3.0 s` target |
| Availability | 99.5% target, with a vector-store outage fallback |
| Rollback | Canary rollback target under 30 seconds |
| Monthly infrastructure | `≤ $1,800` design target; `$1,740` estimated run rate in the architecture |

These are **design targets and estimates**, not benchmark results from the included PoC.

## Architecture views

The diagrams use consistent component naming across the C1–C4 views. Each preview links to its editable Draw.io source.

| View | Focus | Preview | Editable source |
| --- | --- | --- | --- |
| C1 | System context, actors, identity, monitoring, and PDPL boundary | [PNG](diagrams/c1_system_context_diagram_draw_io.drawio.png) | [Draw.io](diagrams/c1_system_context_diagram_draw_io.drawio) |
| C2 | Service deployment, GPU cluster, LLM gateway, and model registry | [PNG](diagrams/C2%20arabic_q_a_bot_service_deployment_diagram.drawio.png) | [Draw.io](diagrams/C2%20arabic_q_a_bot_service_deployment_diagram.drawio) |
| C3 | Offline ingestion and online inference paths | [PNG](diagrams/C3%20Arabic%20Q%26A%20Bot%20Architecture.drawio.png) | [Draw.io](diagrams/C3%20Arabic%20Q%26A%20Bot%20Architecture.drawio) |
| C4 | Code-level view and Round-2 agentic extension points | [PNG](diagrams/c4_code_level_round_2_agentic_extension_diagram_draw_io.drawio.png) | [Draw.io](diagrams/c4_code_level_round_2_agentic_extension_diagram_draw_io.drawio) |

## Design decisions

The decision record documents the context, alternatives, and consequences for the architecture:

- **OCR confidence gate:** use tiered OCR/VLM processing and route low-confidence pages to human review.
- **Arabic retrieval:** combine dense and sparse retrieval, followed by reranking, to balance semantic matching with exact clauses and product identifiers.
- **Conversation memory:** retain recent turns and compact older context to bound prompt size.
- **Model operations:** use an LLM gateway, a sovereign model registry, and monitored canary rollbacks.

See [Architectural Decision Records](adr/Architectural%20Decision%20Records.docx) for the full ADR document.

## Security and release gates

The architecture proposes the following safeguards and release checks:

- Mask National IDs, IBANs, and phone numbers before data is stored or returned.
- Delimit retrieved content so document text is treated as untrusted input; block detected prompt-injection attempts.
- Require grounded answers with document/page citations, or return a refusal when the evidence is insufficient.
- Evaluate retrieval, faithfulness, citation accuracy, OCR quarantine, and safety before release.
- Progress canary traffic through 5%, 25%, and 100%; roll back on latency or error-rate regressions.

The architecture describes a 150-case Arabic evaluation approach. The included PoC has a separate, smaller **8-case** offline evaluation suite and a simulated OCR confidence gate; its results should not be confused with production evaluation evidence.

## Round-2 agentic extension points

The architecture document describes future, bounded tool-use seams:

- `RBACToolRegistry` — expose read-only CRM or inventory tools under the caller’s RBAC scopes.
- `GatewayToolBudgetPolicy` — normalize tool schemas and cap tool-loop steps and token usage.
- `HITLApprovalCheckpoint` — pause external write actions for explicit human approval.

These are architecture extension points, not currently implemented tool integrations in the PoC. See the [capstone architecture document](capstone/Enterprise%20AI%20Architecture%20Document.docx).

## Run the proof of concept

The default mock mode uses only the Python standard library and SQLite; no API key or third-party package is required. Use Python 3.10 or newer.


Run the offline evaluation suite and release-gate check:

```bash
python poc/evals.py
```

### Optional live LLM providers

Gemini is the recommended hosted option for this demo. The default model is `gemini-3.5-flash-lite`, a low-cost Flash-Lite model listed in Google's Gemini model documentation. Pricing and model availability can change; see [Gemini models and pricing](https://ai.google.dev/gemini-api/docs/models) before using the API. The PoC also supports a local Ollama endpoint. Mock mode remains the zero-key default.

Install the optional Google Gen AI SDK only if you want to use Gemini:

```bash
python -m pip install google-genai
```

**PowerShell**

```powershell
$env:LLM_PROVIDER = "gemini"
$env:GEMINI_API_KEY = "your_api_key"
python poc/app.py
```

The UTF-8 settings above help if Arabic appears as boxes or question marks. PowerShell may still display Arabic in the wrong order because the terminal does not provide reliable RTL layout. The app now writes a browser-formatted RTL transcript to `poc/demo_output.html` when it finishes. Open it after running the PoC:

```powershell
Start-Process .\poc\demo_output.html
```

Use the HTML page for the screen recording; it sets Arabic language and RTL direction and separates Latin citations from Arabic text.

To select another available Gemini model, set `GEMINI_MODEL` as well. The default is `gemini-3.5-flash-lite`.

Pull the Ollama model once before starting the PoC:

```powershell
ollama pull qwen2.5:7b
```

```powershell
$env:LLM_PROVIDER = "ollama"
$env:OLLAMA_MODEL = "qwen2.5:7b"
python poc/app.py
```

**Bash**

```bash
LLM_PROVIDER=gemini GEMINI_API_KEY=your_api_key python poc/app.py
LLM_PROVIDER=ollama OLLAMA_MODEL=qwen2.5:7b python poc/app.py
```

The sample knowledge base and OCR scores are defined in code. The OCR/VLM pipeline, vector database, production data residency controls, and monitoring/rollback infrastructure are represented by simulations or architecture artifacts rather than deployed services.

## Demo video: 

**Demo video:** Add the shareable video URL here after recording: `https://drive.google.com/file/d/1_XPX_3JEUbp73ozHjgiFUu6ObrvNhyyR/view?usp=sharing`

## Repository map

| Path | Contents |
| --- | --- |
| [`poc/`](poc) | Runnable Python vertical slice and 8-case evaluation suite |
| [`diagrams/`](diagrams) | C1–C4 diagrams in editable Draw.io and PNG formats |
| [`adr/`](adr) | Architectural Decision Records document |
| [`capstone/`](capstone) | [Architecture document](capstone/Enterprise%20AI%20Architecture%20Document.docx) and [walkthrough slides](capstone/Arabic%20Scanned-Document%20%26%20Brochure%20Q%26A%20Bot%20%E2%80%94%20Capstone%20Walkthrough.pptx) |
| [`docs/`](docs) | Supporting assignment notes and architecture deliverables |

### Supporting documents

- [Assignment 1 — AI Architecture](docs/AI%20Architecture%20Assignment%201.docx)
- [Assignment 2 — FBT Architecture Notes](docs/Assignemnt%202%20To_Be_FBT_Architecture_Notes.docx)
- [Assignment 4 — Arabic Scanned-Document and Brochure Q&A Bot Notes (DOCX)](docs/Assignment%204%20arabic_scanned_document_brochure_q_a_bot_architecture_notes%20(1).docx)
- [Assignment 4 — Arabic Scanned-Document and Brochure Q&A Bot Notes (PDF)](docs/Assignemnt%204%20arabic_scanned_document_brochure_q_a_bot_architecture_notes.pdf)
- [Assignment 5 — Service Deployment and Multi-Turn Context (DOCX)](docs/Assignemnt%205%20Service%20Deployment%20Architecture%20%26%20Multi-Turn%20Context%20Engineering.docx)
- [Assignment 5 — Service Deployment and Multi-Turn Context (PDF)](docs/Assignment%205%20Service%20Deployment%20Architecture%20%26%20Multi-Turn%20Context%20Engineering.pdf)
