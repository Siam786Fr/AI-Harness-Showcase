# AI Harness - Showcase

> **A self-hosted, model-agnostic agentic workspace built for human-governed execution, multi-LLM routing, and auditable AI workflows.**

![Status](https://img.shields.io/badge/status-private%20pre--pilot%20hardening-informational)
![Scope](https://img.shields.io/badge/repository-product%20showcase%20only-slate)
![Stack](https://img.shields.io/badge/stack-Python%20%7C%20TypeScript%20%7C%20Next.js%20%7C%20FastAPI-blue)

> **Repository Scope & Licensing Notice:** This public repository is a visual and technical showcase created to present the product vision, operational capabilities, and engineering methodology behind **AI Harness** (internally prototyped under the interface codename *Agent786*). **The core codebase is proprietary and maintained in private repositories** while undergoing pre-pilot security hardening. No source code, internal prompts, or proprietary orchestration internals are published here.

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

Most conversational AI wrappers optimize for frictionless generation at the expense of operational control: data leaves the organization without clear boundaries, tool calls execute with implicit permissions, token costs accumulate unpredictably, and the application logic is tightly coupled to a single model vendor.

**AI Harness** addresses those constraints as first-class engineering requirements:

- **Provider Independence:** Application logic never calls a vendor SDK directly. Every inference request flows through a unified OpenAI-compatible routing layer so frontier, regional, or self-hosted models can be swapped, compared, or combined through configuration.
- **Human-in-the-Loop Governance:** External actions require explicit human authorization before execution. Write operations and sensitive tool calls surface human-readable previews rather than opaque raw payloads.
- **Bounded Execution:** Every run is constrained by strict ceilings on reasoning steps, tool invocations, wall-clock duration, token volume, and monetary cost. If exact cost telemetry is unavailable for a call, execution halts safely instead of assuming zero cost.
- **Untrusted External Context:** Web pages, uploaded documents, and connector payloads are treated strictly as untrusted data, never as executable instructions.
- **Verifiable Grounding & Telemetry:** Every response reports numbered source citations (explicitly flagging any citation not backed by a tool call in the current run) alongside exact step count, token usage, latency, and measured cost.

---

## 2. Multi-LLM Orchestration & Collaboration

The project explores multi-LLM collaboration at two complementary levels: **runtime inference orchestration** inside the product, and **multi-agent engineering workflows** used to build and verify the platform itself.

### Runtime Multi-LLM Capabilities

- **Model-Agnostic Gateway:** Unified routing via model capability tiers (for example fast daily execution vs. deeper analytical reasoning) decoupled from underlying providers.
- **Side-by-Side Model Comparison:** Built-in workflow to evaluate two distinct models on the same prompt under identical step and budget constraints, enabling empirical selection based on quality, latency, and actual cost.
- **Post-Execution Verifier Pass:** Optional verification loop where a dedicated review pass inspects the synthesized output against task requirements before delivery, bounded by a strict retry cap.
- **Locality & Governance Controls:** Model metadata tracking (provider, hosting region, and deployment mode) to support strict data-residency requirements.

### Multi-LLM Engineering Workflow

Beyond runtime routing, AI Harness is developed using a structured multi-LLM delivery loop in which distinct frontier models hold separated responsibilities under human authority:

1. **Task Scoping & Specification:** Breaking product increments into bounded, non-overlapping engineering briefs with explicit acceptance criteria.
2. **Scoped Implementation:** Coding agents execute isolated feature or hardening tasks (one task per branch) with test-first requirements.
3. **Independent AI Verification:** A separate frontier model acts as an independent reviewer, re-running test suites, checking scope boundaries, and auditing diffs for regressions or security pitfalls without holding merge permissions.
4. **Technical Arbitration & Human Merge Gate:** Final architectural review and real-environment validation precede human-only merge decisions.

---

## 3. Delegation, Coordination & Automation

AI Harness is designed so an operator can delegate multi-step research and knowledge-work tasks without surrendering oversight:

- **Visible Task Planning (`Plan` Mode):** On complex requests, the agent maintains a live, structured task list visible in the right-hand inspector, updating step status as work progresses while still gating every real external tool call on human approval.
- **Risk-Tiered Tool Permissions:** Granular per-tool policies (`Ask every time`, time-bounded session grants, or disabled) combined with a server-enforced `Read-only` mode that blocks any state-mutating tool regardless of prompt content.
- **Context Compaction & Working Notes:** Isolated per-task workspaces allow the agent to record intermediate working notes and compact verbose tool outputs so multi-step runs remain coherent within context limits.
- **Versioned Deliverables & Artifacts:** Structured outputs (Markdown reports, diffs, spreadsheet/presentation previews, and print-ready PDF exports) are versioned with full history inspection and one-click rollback.
- **Next-Stage Coordination (Roadmap):** Scheduled recurring watch tasks, declarative plugin permissions, and structured agent-to-agent (A2A) delegation protocols are currently in active development. In keeping with the interface honesty principle, unfinished modules (`Automations`, `Plugins`) are explicitly badged as `demo` or `coming soon` in the UI rather than presented as live.

---

## 4. Feature Maturity Matrix (Operational vs. In Development)

To maintain strict engineering transparency, capabilities are categorized below according to their real status in the current codebase:

| Capability Area | Current Status | Notes |
|---|---|---|
| **Multi-LLM routing & exact cost accounting** | **Operational** | OpenAI-compatible gateway, per-run and cumulative budget caps, pre-run dry simulation |
| **Grounded web search & hardened page reading** | **Operational** | Self-hosted meta-search, HTTPS-only fetch with SSRF/rebinding protections, numbered source verification |
| **Human-in-the-loop approval gates** | **Operational** | Default-deny modal before tool execution, structured deliverable previews, domain-scoped page grants |
| **Chained audit log & run telemetry** | **Operational** | Tamper-evident audit trail, exact token/step/duration/cost reporting, sensitive-data alert banner |
| **Structured document ingestion (`.txt`, `.md`, `.csv`, `.json`)** | **Operational** | Bounded size/depth parsing, untrusted-data framing; PDF/Office ingestion in active PR review |
| **Read-only mailbox inspection** | **Operational** | Server-side OAuth redirect flow, strict read-only listing/summarization with human approval per read |
| **Task planning (`Plan` mode) & verifier loop** | **Implemented (opt-in)** | Available in codebase behind configuration flags; undergoing pre-pilot reliability hardening |
| **Per-task workspaces, working notes & versioned artifacts** | **Implemented (opt-in)** | Isolated task notes, context compaction, version history with inline diffing and restore |
| **Declarative MCP connector inspection** | **Implemented (opt-in)** | Administrator-declared connectors with read-only UI inspection |
| **Sandboxed code & table execution** | **In Development** | Isolated execution container scheduled after current hardening cycle |
| **Scheduled background automation & watch** | **UI Preview / Roadmap** | Interface preview available; backend scheduler and notification pipeline planned |
| **Plugin ecosystem & Agent-to-Agent (A2A) delegation** | **UI Preview / Roadmap** | Architecture specified; slated for upcoming openness milestone |
| **Multi-user accounts & enterprise SSO** | **In Development** | Present in codebase as disabled drafts; current pilot targets single-operator deployment |

---

## 5. Interface Walkthrough

*Note: Screenshots below are captured from the sanitized simulation mode of the current French-localized build (`Utilisateur / Profil simule`, fictional `exemple.org` domains, and synthetic metrics).*

### Grounded Research & Versioned Artifacts

Every run displays executed tools, numbered citations (flagging unverified URLs), and exact execution metrics (`steps`, `tokens`, `duration`, `cost`), paired with a side-by-side artifact viewer supporting inline version diffs and rollback.

![Grounded Research and Versioned Artifacts](assets/screenshots/02-sourced-research-and-artifacts.png)

### Working Notes, Context Compaction & Injection Defense

External web content is evaluated as untrusted data. During multi-step research, the agent organizes intermediate findings in isolated working notes and compacts long search traces.

![Working Notes and Prompt Injection Defense](assets/screenshots/03-working-notes-and-injection-guard.png)

### Human-in-the-Loop Deliverable Preview

Before any write-capable tool executes, the Harness pauses execution and renders a structured preview of the proposed output (such as spreadsheet sheets, rows, and columns) so the operator can inspect and approve or reject the action with keyboard shortcuts.

![Human Approval Gate with Structured Preview](assets/screenshots/04-human-approval-preview.png)

### Granular Tool Governance

Operators control permissions tool by tool, manage expiring session authorizations, monitor budget consumption, and clearly see which platform modules are live versus upcoming (`demo` / `BIENTOT`).

![Per-Tool Permissions and Governance](assets/screenshots/05-tool-permissions-governance.png)

---

## 6. Engineering Philosophy: Structured Vibe Coding

AI-assisted development ("Vibe Coding") unlocks dramatic iteration speed, but unguided generation quickly leads to fragile architecture, silent security regressions, and unmaintainable diffs.

My approach pairs **high-leverage AI generation** with **strict software engineering guardrails**:

- **Architecture & Contracts First:** Humans define system boundaries, threat models, data schemas, and non-negotiable invariants before delegating implementation to coding agents.
- **Test-First Verification:** Every feature or bugfix requires deterministic success, failure, and authorization tests running entirely offline against realistic fakes (zero paid API calls or flaky network dependencies in CI).
- **Automated Quality Gates:** Strict static typing, linting, formatting, unit tests, accessibility checks, and end-to-end browser scenarios enforce baseline quality on every pull request.
- **Adversarial Replay Bench:** Agentic behavior is tested against synthetic trap pages containing prompt-injection payloads to verify that untrusted data never triggers unauthorized tool calls.
- **Cross-Model Review:** Using independent LLMs to challenge plans and audit diffs catches blind spots that single-model workflows routinely miss.

---

## 7. Focus on Agentic AI & Emerging Technologies

Building AI Harness is driven by hands-on experimentation across the hardest practical problems in modern Agentic AI:

- **Reliable Tool Use Under Constraints:** Designing interruption-and-resume state graphs where human approvals, timeouts, and budget ceilings pause or terminate execution cleanly without corrupting session state.
- **Cost-Aware Reasoning:** Measuring exact inference cost per step and exploring routing strategies between fast lightweight models and frontier reasoning models such as **Grok**.
- **Defense-in-Depth for Web Agents:** Combining network-level protections (strict HTTPS, private IP blocking, DNS pinning) with context-level isolation against indirect prompt injection.
- **Interoperability Standards:** Adopting emerging agent ecosystems including the Model Context Protocol (MCP) and preparing for structured Agent-to-Agent (A2A) coordination.

With **Grok for Builders**, my goal is to expand multi-model benchmarking, stress-test complex reasoning and verification loops with Grok models, and accelerate the upcoming multi-agent delegation and automation milestones.

---

## 8. Technology Stack

Only standard, non-sensitive open technologies used in the platform are listed below:

| Layer | Technologies |
|---|---|
| **Backend & API** | Python 3.12+, FastAPI, Pydantic v2 (strict validation), Server-Sent Events (SSE) |
| **Agentic Runtime** | LangGraph, LangChain, stateful checkpointing |
| **LLM Routing** | LiteLLM Proxy (OpenAI-compatible multi-provider gateway) |
| **Web Interface** | Next.js, React 19, TypeScript (strict), Tailwind CSS, Headless UI |
| **Search & Persistence** | SearXNG (self-hosted meta-search), SQLite (PostgreSQL migration in progress) |
| **Quality & Testing** | Pytest, Mypy (`--strict`), Ruff, Vitest, Playwright, Axe accessibility checks |
| **Deployment** | Docker Compose, non-root containers, optional self-hosted Langfuse observability |

---

## 9. Open-Source Ambition

While the core AI Harness repository remains private during its current security-hardening phase, contributing back to the open-source AI engineering ecosystem is a central long-term objective:

- **Open Evaluation & Security Benchmarks:** Publishing standalone prompt-injection trap suites and reproducible evaluation harnesses for web-browsing agents.
- **Reusable Guardrail Primitives:** Sharing modular patterns for bounded agent execution, human-in-the-loop state interruptions, and SSRF-safe retrieval tools.
- **Transparent Engineering Field Notes:** Documenting real-world lessons on multi-LLM orchestration, cost control, and structured AI-assisted software delivery.

---

## Contact & Links

- **GitHub Profile:** [@Siam786Fr](https://github.com/Siam786Fr)
- **Project Status:** Private development - Showcase prepared for technical review.

*Copyright (c) 2026 Siam786Fr. All rights reserved. Visual assets and documentation in this repository are published for portfolio and technical evaluation purposes only.*
