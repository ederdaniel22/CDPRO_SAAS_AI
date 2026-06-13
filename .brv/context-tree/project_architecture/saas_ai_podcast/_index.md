---
children_hash: 9f8fd65ca3d7464d53b908912785d7cc7313b9f517e670687e5a89b44ba744ca
compression_ratio: 0.5751351351351351
condensation_order: 1
covers: [podcast_saas_architecture.md, saas_ai_podcast_architecture.md]
covers_token_total: 925
summary_level: d1
token_count: 532
type: summary
---
# Project Architecture Overview: AI Podcast SaaS

This summary consolidates architectural and procedural documentation for the AI Podcast SaaS. For granular details, refer to the source entries: `podcast_saas_architecture.md` and `saas_ai_podcast_architecture.md`.

## Core System Architecture
The platform is built on a modern, reactive stack designed for background-intensive tasks:
*   **Frontend/Framework:** Next.js 16.
*   **Backend & Database:** Convex (database, functions, and schema management).
*   **Background Orchestration:** Inngest, utilized for reliable audio processing and multi-stage AI agent workflows.
*   **Authentication:** Clerk.
*   **Workflow Pattern:** Upload -> Inngest Orchestration -> AI Processing -> Convex Persistence.
*   **Documentation:** Key project-level metadata, including pricing and security models, is maintained in root files `PRICING.md` and `SECURITY_MODEL.md`.

## Agent-Based Development Protocol
The project utilizes a structured agent-organizer methodology to manage development lifecycle and complex problem solving:

### Agent Roles & Deliverables
*   **Agent Organizer:** Strategic analyst/delegator. Mandated for all major tasks (code gen, refactoring, planning). Outputs include Project Analysis, Configured Agent Team, and Delegation Strategy.
*   **Backend Architect:** Responsible for Executive Summaries, Architecture, API Contracts, Data Schema, and Tech Stack justification.
*   **Security Auditor:** Generates reports detailing severity, reproduction steps, and remediation.
*   **TypeScript Pro:** Enforces strict type safety; prohibits `any` usage.

### Coordination & Decision Logic
*   **Team Composition:** Standard tasks use 3 agents; complex multi-domain projects scale team size accordingly.
*   **Coordination Patterns:** Sequential, Parallel, Validation, and Iterative.
*   **Follow-up Decision Tree:** 
    *   Simple tasks: Direct response.
    *   Moderate tasks: Subset of 3 agents.
    *   Complex tasks: Re-invoke Agent Organizer.
*   **Tooling:** Recommended MCP servers include `sequential-thinking`, `context7`, `magic 21st-dev`, and `playwright`.