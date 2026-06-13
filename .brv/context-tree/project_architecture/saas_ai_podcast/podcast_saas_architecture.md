---
title: Podcast SaaS Architecture
summary: Architecture documentation for AI Podcast SaaS including Inngest workflows, Convex backend, and Next.js frontend.
tags: []
related: [project_architecture/saas_ai_podcast/saas_ai_podcast_architecture.md]
keywords: []
createdAt: '2026-06-13T00:03:44.112Z'
updatedAt: '2026-06-13T00:03:44.112Z'
---
## Reason
Curate project architecture and implementation details from current context

## Raw Concept
**Task:**
Document SaaS AI Podcast architecture

**Changes:**
- Initial documentation of project structure and core services

**Flow:**
Upload podcast -> Inngest workflow -> AI processing -> Convex storage

**Timestamp:** 2026-06-13

## Narrative
### Structure
Next.js 16 frontend with Convex backend and Inngest for background job orchestration.

### Dependencies
Convex, Inngest, Next.js

### Highlights
Uses Inngest for reliable background processing of audio files and AI agents.

## Facts
- **Agent Organizer**: The Agent Organizer acts as a strategic analyst and delegator that does not implement code.
- **Agent Organizer**: The Agent Organizer must output Project Analysis, Configured Agent Team, and Delegation Strategy.
- **Team Composition**: Teams should consist of 3 agents for common tasks and larger teams for complex multi-domain projects.
- **Protocolo de Dispatch**: Delegation to the agent-organizer is mandatory for code generation, refactoring, debugging, project analysis, new features, testing, documentation, and planning.
- **Follow-up Decision Tree**: The follow-up decision tree dictates that simple tasks are answered directly, moderate tasks use a subset of up to 3 agents, and complex tasks require re-running the agent-organizer.
- **Coordination Patterns**: Coordination patterns include Sequential, Parallel, Validation, and Iterative.
- **MCP Servers**: Recommended MCP servers include sequential-thinking, context7, magic 21st-dev, and playwright.
- **backend-architect**: The backend-architect agent must output an Executive Summary, Architecture, API Contracts, Data Schema, Tech Stack Rationale, and Key Considerations.
- **security-auditor**: The security-auditor agent must output a report with severity levels, steps to reproduce, and remediation code.
- **typescript-pro**: The typescript-pro agent follows a philosophy where type safety is prioritized and 'any' is a last resort.
