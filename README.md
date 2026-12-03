# ACER — Local Autonomous Defensive Security Testing Agent (Showcase)

> **Note:** This repository is a public **engineering & architecture showcase** for the ACER local prototype.

**Status:** Local Offline Engineering Prototype *(air-gapped execution; non-commercial)*

---

## Problem & Design Goal
Traditional DAST scanners generate high false-positive rates, while cloud-based AI security tools cannot be used in sensitive or air-gapped environments. ACER runs 100% locally with deterministic safety guardrails so an LLM acts only as a structured planner—never executing arbitrary shell commands.

## Deterministic Safety & Verification Architecture

```mermaid
flowchart TD
    T["Target Web App (e.g. OWASP Juice Shop)"] --> SE["Strict Scope & Policy Engine"]
    LLM["Local LLM via Ollama + ChromaDB (OWASP WSTG RAG)"] -->|"Structured JSON Plan"| SE
    SE -->|"In-Scope & Safe"| HITL["Human-in-the-Loop Approval Gate"]
    HITL --> TE["12 Registered Safe Probing Tools"]
    TE --> PE["Dual-Proof Validator (>= 2 Independent Reproducible Proofs)"]
    PE --> DB[("Append-Only SQLite Audit Trail (SHA-256)")]
    DB --> UI["Web Dashboard, CLI & Markdown/JSON/PDF Reports"]
```

## Key Engineering Highlights
- **Air-Gapped Local Intelligence:** Powered by Ollama local models and ChromaDB offline RAG referencing OWASP WSTG.
- **Strict Safety Guardrails:** Out-of-scope domains/ports are blocked at the controller layer; destructive SQL/shell keywords are filtered; high-risk actions require human approval.
- **Proof Over Guesswork:** Findings are only confirmed when validated by at least two independent, reproducible non-destructive proofs.
- **Verification:** **299 automated tests passed from 303 collected** (`pytest`), tested against OWASP Juice Shop across **133 Git commits**.

## Tech Stack
`Python 3.11+` · `FastAPI` · `Uvicorn` · `Pydantic v2` · `Click` · `httpx` · `structlog` · `Ollama` · `ChromaDB` · `SQLite` · `pytest` · `Docker`
