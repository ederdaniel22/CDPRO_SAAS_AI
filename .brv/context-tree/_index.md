---
children_hash: 6da34ab16b0b9e2bb5a207ac98c9c8fe2828cf12e011aa4c2dbb832062d6d4d3
compression_ratio: 0.7981818181818182
condensation_order: 3
covers: [project_architecture/_index.md]
covers_token_total: 550
summary_level: d3
token_count: 439
type: summary
---
# Structural Summary: AI Podcast SaaS Architecture (Level D3)

This summary consolidates the architectural and operational framework for the AI Podcast SaaS, serving as a high-level index for the `project_architecture/` domain.

## Core System Architecture
The platform is designed for background-intensive, reactive event processing:
* **Infrastructure Stack:** Next.js 16 (UI), Convex (DB/Functions), Inngest (Orchestration), and Clerk (Auth).
* **Workflow Lifecycle:** File Upload → Inngest Execution → AI Processing → Convex Persistence.
* **Governance:** Compliance and billing models are centralized in `PRICING.md` and `SECURITY_MODEL.md`.
* **Details:** See `podcast_saas_architecture.md` and `saas_ai_podcast_architecture.md` for implementation specifics.

## Agent-Based Development Protocol
Development relies on an agent-organizer methodology to manage complex task decomposition and execution.

### Functional Roles
* **Strategic Coordination:** The **Agent Organizer** manages team configuration and task delegation.
* **Technical Domains:** Supported by **Backend Architect** (contracts/schema), **Security Auditor** (remediation/severity), and **TypeScript Pro** (type safety/strict quality).

### Operational Patterns
* **Execution Models:** Supports Sequential, Parallel, Validation, and Iterative patterns.
* **Scaling:** Team size is dynamically scaled based on task complexity; the Organizer re-evaluates configurations as needed.
* **Standardized Tooling:** Integration with `sequential-thinking`, `context7`, `magic 21st-dev`, and `playwright`.

For drill-down into specific architectural decisions and development workflows, refer to the parent `project_architecture/_index.md` and individual topic files within `saas_ai_podcast/`.