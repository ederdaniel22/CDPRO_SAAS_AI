---
children_hash: 09ae3d472b9e4d474bb9d552d6cddb6d8618e84ec423e26d2b6153d438dafe4a
compression_ratio: 0.8003300330033003
condensation_order: 2
covers: [saas_ai_podcast/_index.md]
covers_token_total: 606
summary_level: d2
token_count: 485
type: summary
---
# Structural Summary: AI Podcast SaaS Architecture

This entry provides a high-level overview of the AI Podcast SaaS architecture and the associated agent-based development protocol. For granular technical specifications, refer to `podcast_saas_architecture.md` and `saas_ai_podcast_architecture.md`.

## Core System Architecture
The platform utilizes a reactive, background-intensive stack focused on reliability and workflow automation:
*   **Tech Stack:** Next.js 16 (frontend), Convex (database/functions), and Inngest (orchestration).
*   **Authentication:** Clerk integration.
*   **Workflow Flow:** File Upload → Inngest Orchestration → AI Processing → Convex Persistence.
*   **Governance:** Project-level metadata and compliance definitions are maintained via `PRICING.md` and `SECURITY_MODEL.md`.

## Agent-Based Development Protocol
The development lifecycle is managed by a structured agent-organizer methodology to ensure complex problem-solving and task delegation.

### Agent Roles
*   **Agent Organizer:** Strategic analyst responsible for task decomposition and team configuration.
*   **Backend Architect:** Manages API contracts, schema integrity, and tech stack justifications.
*   **Security Auditor:** Conducts severity assessment, reproduction analysis, and remediation planning.
*   **TypeScript Pro:** Enforces strict type safety and code quality standards (no `any`).

### Coordination & Decision Logic
*   **Team Composition:** Standard operations utilize a 3-agent team; complexity is managed by scaling team size or re-invoking the Agent Organizer.
*   **Coordination Patterns:** Supports Sequential, Parallel, Validation, and Iterative execution models.
*   **Decision Tree:** Task complexity determines the escalation path, ranging from direct agent response to full team re-organization.
*   **Tooling:** Standardized MCP support includes `sequential-thinking`, `context7`, `magic 21st-dev`, and `playwright`.