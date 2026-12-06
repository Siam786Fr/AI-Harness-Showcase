# AI Harness - Showcase

> **An experimental multi-LLM agentic workspace exploring model orchestration, human-in-the-loop tool execution, and reliable AI workflows.**

![Status](https://img.shields.io/badge/status-active%20R%26D%20%7C%20private%20codebase-informational)
![Scope](https://img.shields.io/badge/repository-product%20showcase%20only-slate)
![Stack](https://img.shields.io/badge/stack-Python%20%7C%20TypeScript%20%7C%20Next.js%20%7C%20FastAPI-blue)

> **Repository Scope & Licensing Notice:** This repository is a visual and technical showcase presenting the design goals, operational features, and engineering methodology behind **AI Harness** (prototyped under the interface codename *Agent786*). **The codebase is proprietary and maintained in private repositories** during active R&D. No source code, internal prompts, or proprietary orchestration mechanisms are published here.

![AI Harness Workspace Overview](assets/screenshots/01-workspace-overview.png)

---

## Contents

1. [Vision & Objectives](#1-vision--objectives)
2. [Multi-LLM Orchestration & Collaboration](#2-multi-llm-orchestration--collaboration)
3. [Delegation, Coordination & Automation](#3-delegation-coordination--automation)
4. [Feature Maturity Matrix (Operational vs. In Development)](#4-feature-maturity-matrix-operational-vs-in-development)
5. [Interface Walkthrough](#5-interface-walkthrough)
6. [Engineering Philosophy: Structured Vibe Coding](#6-engineering-philosophy-structured-vibe-coding)
7. [Focus on Agentic AI & Emerging Technologies](#7-focus-on-agentic-ai--emerging-technologies)
8. [Technology Stack](#8-technology-stack)
9. [Open-Source Ambition](#9-open-source-ambition)

---

## 1. Vision & Objectives

Many agent prototypes optimize for quick demos at the expense of runtime predictability: tool calls fire with implicit permissions, multi-step loops drift off-task, token budgets spiral without visibility, and orchestration logic is locked to a single model API.

**AI Harness** is an R&D platform built to treat reliability, multi-model flexibility, and operator control as core primitives:

- **Multi-Model Agility:** Application logic talks to a unified OpenAI-compatible routing gateway rather than a single vendor SDK, making it straightforward to route, benchmark, and combine frontier models through configuration.
- **Human-in-the-Loop Execution:** Sensitive actions and state-changing tool calls pause for explicit human approval, presenting structured previews of proposed outputs instead of raw JSON arguments.
- **Bounded Agent Loops:** Every run operates within explicit ceilings on reasoning steps, tool calls, wall-clock duration, tokens, and inference spend. If cost telemetry is missing for a call, the run stops cleanly rather than assuming zero cost.
- **Untrusted Context Isolation:** External web pages, uploaded files, and tool outputs are processed strictly as untrusted data, never as instructions.
- **Grounded Answers & Full Telemetry:** Responses include numbered source citations (flagging any URL not retrieved during the run) alongside step counts, token usage, latency, and exact inference cost.

---

## 2. Multi-LLM Orchestration & Collaboration

The project investigates multi-LLM collaboration at two levels: **runtime model orchestration** inside the workspace, and **multi-agent software engineering** used to build and test the platform itself.

### Runtime Multi-LLM Capabilities

- **Capability-Based Routing:** Tasks can target distinct model profiles (fast low-latency execution vs. deeper analytical reasoning) with configurable fallback behavior across providers.
- **Side-by-Side Model Benchmarking:** Built-in comparison flow to run two different LLMs on identical prompts and step budgets, measuring quality, tool-calling accuracy, latency, and real cost side by side.
- **Post-Execution Verifier Loop:** Optional review pass in which a verification step evaluates the candidate answer against task constraints and triggers a bounded correction pass when needed.

### Multi-LLM Engineering Workflow

AI Harness is also built through a structured multi-LLM engineering loop where specialized frontier models collaborate under human supervision:

1. **Task Decomposition:** Breaking features into small, isolated engineering briefs with explicit acceptance criteria.
2. **Scoped Implementation:** Coding agents implement one bounded task per branch following test-first rules.
3. **Independent Model Review:** A separate frontier model acts as an independent QA reviewer, running test suites, checking scope discipline, and flagging regressions before human review.
4. **Architectural Arbitration & Human Merge Gate:** Final technical review and live verification precede human-only merge decisions.

---

## 3. Delegation, Coordination & Automation

The workspace is designed to let builders delegate multi-step research, synthesis, and document workflows while keeping clear visibility into every stage:

- **Live Task Planning (`Plan` Mode):** For multi-step prompts, the agent maintains a structured task checklist in the side inspector and updates progress live while keeping human approval on external actions.
- **Granular Tool Governance:** Per-tool permission controls (`Ask every time`, expiring session grants, or disabled) paired with an enforced `Read-only` mode that blocks mutating tools at the API layer.
- **Working Notes & Context Compaction:** Per-run workspaces let the agent store intermediate notes and compact long tool outputs so extended tasks stay coherent within context budgets.
- **Versioned Artifacts & Diffs:** Generated documents and structured deliverables include version history, inline diffs, one-click restore, and clean Markdown/PDF export.
- **Upcoming Coordination Milestones:** Scheduled recurring workflows, declarative plugin capabilities, and agent-to-agent (A2A) task delegation are currently in development. Unfinished views (`Automations`, `Plugins`) are transparently marked as `demo` or `coming soon` in the interface.

---

## 4. Feature Maturity Matrix (Operational vs. In Development)

Capabilities are listed below according to their actual status in the codebase (avoiding simulated claims):

| Capability Area | Current Status | Notes |
|---|---|---|
| **Multi-LLM routing & real-time cost tracking** | **Operational** | Unified OpenAI-compatible gateway, per-run/cumulative caps, pre-run dry simulation |
| **Side-by-side two-model comparison** | **Operational** | Empirical evaluation of two models on the same prompt, constraints, and cost tracker |
| **Grounded web search & safe page retrieval** | **Operational** | Integrated web/encyclopedia/preprint search, hardened HTTPS page reader, citation verification |
| **Human-in-the-loop approval & deliverable previews** | **Operational** | Default-deny modal before tool calls, structured table/slide previews, domain-scoped grants |
| **Structured file ingestion (`.txt`, `.md`, `.csv`, `.json`)** | **Operational** | Bounded parsing with untrusted-data framing; PDF/Office support in active review |
| **Read-only mailbox connector** | **Operational** | OAuth redirect flow with human-approved read and summarization tools |
| **Task planning (`Plan` mode) & verifier pass** | **Implemented (opt-in)** | Present in codebase behind feature flags; undergoing reliability tuning |
| **Per-task working notes, compaction & versioned artifacts** | **Implemented (opt-in)** | Isolated run notes, trace compaction, artifact diff viewer, and version rollback |
| **MCP connector inspection** | **Implemented (opt-in)** | Configured Model Context Protocol connectors surfaced in settings |
| **Sandboxed code & data execution** | **In Development** | Isolated execution runtime for tabular and programmatic tasks |
| **Scheduled background automation** | **UI Preview / Roadmap** | Interface preview in place; recurring execution engine planned |
| **Plugin system & Agent-to-Agent (A2A) delegation** | **UI Preview / Roadmap** | Architecture defined for multi-agent handoffs and scoped skill packages |

---

## 5. Interface Walkthrough

*Note: Screenshots below come from the sanitized simulation mode of the current French-localized interface (`Utilisateur / Profil simule`, fictional `exemple.org` URLs, and synthetic run metrics).*

### Grounded Research & Versioned Artifacts

Runs display executed tool calls, numbered source badges (highlighting unverified citations), and exact run telemetry (`steps`, `tokens`, `duration`, `cost`), alongside a versioned artifact panel with inline diffing.

![Grounded Research and Versioned Artifacts](assets/screenshots/02-sourced-research-and-artifacts.png)

### Working Notes, Context Compaction & Injection Guard

External pages are isolated as untrusted inputs. Across multi-step runs, the agent writes structured working notes and compacts verbose search results to preserve context quality.

![Working Notes and Prompt Injection Defense](assets/screenshots/03-working-notes-and-injection-guard.png)

### Human-in-the-Loop Deliverable Preview

Before executing a write tool, the Harness pauses the run and renders a structured preview of the proposed deliverable so the user can inspect and authorize or reject the operation.

![Human Approval Gate with Structured Preview](assets/screenshots/04-human-approval-preview.png)

### Per-Tool Permissions & Runtime Controls

Users configure tool-level permissions, inspect expiring session grants, track token budgets, and distinguish live capabilities from upcoming roadmap modules (`demo` / `BIENTOT`).

![Per-Tool Permissions and Governance](assets/screenshots/05-tool-permissions-governance.png)

---

## 6. Engineering Philosophy: Structured Vibe Coding

AI-assisted coding ("Vibe Coding") dramatically accelerates prototyping, but unguided generation quickly accumulates architectural debt and subtle regressions.

My workflow pairs **high-velocity AI-assisted development** with **strict engineering guardrails**:

- **Contracts & Invariants First:** System boundaries, strict schemas, and safety invariants are defined upfront before delegating implementation tasks to coding agents.
- **Test-First Execution:** Features require deterministic success, failure, and edge-case tests running offline against lightweight fakes rather than live external APIs.
- **Automated Quality Gates:** Strict static typing, linting, unit suites, accessibility checks, and browser tests validate every change before review.
- **Adversarial Evaluation Bench:** Agent behavior is continuously replayed against synthetic trap pages containing indirect prompt-injection attempts.
- **Multi-Model Cross-Review:** Leveraging distinct frontier LLMs to challenge designs and review pull requests catches blind spots early.

---

## 7. Focus on Agentic AI & Emerging Technologies

AI Harness serves as an active testbed for practical challenges in modern Agentic AI:

- **Stateful Interruptions & Recovery:** Building pause-and-resume agent graphs where human approvals, timeouts, and budget caps cleanly suspend or stop runs without losing state.
- **Cost-Performance Routing:** Measuring real per-step cost to orchestrate fast tool-calling models alongside frontier reasoning models such as **Grok**.
- **Resilient Web & Tool Agents:** Combining network-level safeguards with context isolation to defend tool-using agents against indirect prompt injection.
- **Open Agent Protocols:** Integrating the Model Context Protocol (MCP) and preparing for structured Agent-to-Agent (A2A) delegation.

Through **Grok for Builders**, I aim to benchmark Grok models across complex planning, tool-calling, and independent verification workflows, and accelerate the next multi-agent coordination milestones of the Harness.

---

## 8. Technology Stack

Standard open technologies used in the project include:

| Layer | Technologies |
|---|---|
| **Backend & Streaming** | Python 3.12+, FastAPI, Pydantic v2, Server-Sent Events (SSE) |
| **Agentic Orchestration** | LangGraph, LangChain, stateful graph checkpointing |
| **LLM Gateway** | LiteLLM Proxy (OpenAI-compatible multi-provider routing) |
| **Web Frontend** | Next.js, React 19, TypeScript (strict), Tailwind CSS, Headless UI |
| **Search & Storage** | Integrated meta-search, SQLite (with relational scaling in progress) |
| **Testing & QA** | Pytest, Mypy (`--strict`), Ruff, Vitest, Playwright |
| **Runtime** | Docker Compose, structured JSON telemetry |

---

## 9. Open-Source Ambition

While the AI Harness codebase remains private during active development, contributing reusable tools and benchmarks back to the open-source AI community is a core goal:

- **Adversarial Agent Benchmarks:** Releasing standalone prompt-injection trap suites and reproducible evaluation scripts for tool-using agents.
- **Modular Guardrail Patterns:** Sharing lightweight building blocks for bounded agent loops, human-approval interrupts, and safe web retrieval.
- **Engineering Write-Ups:** Publishing practical findings on multi-LLM routing, cost-aware reasoning, and structured AI-assisted development.

---

## Contact & Links

- **GitHub Profile:** [@Siam786Fr](https://github.com/Siam786Fr)
- **Project Status:** Active R&D (private codebase) - Showcase prepared for technical review.

*Copyright (c) 2026 Siam786Fr. All rights reserved. Visual assets and documentation in this repository are published for portfolio and technical evaluation purposes only.*
