Key Points:
- The architecture utilizes a Next.js 16 frontend, Convex backend, and Inngest for reliable background job orchestration.
- The core workflow involves uploading audio files, triggering Inngest workflows, and processing via AI agents before storage in Convex.
- The project enforces a strict agent-based development protocol, requiring an "Agent Organizer" for task delegation and strategic planning.
- Development teams are structured with a minimum of 3 agents, scaling up for complex multi-domain tasks.
- The system mandates specific output formats for specialized agents like the backend-architect and security-auditor to ensure consistency.
- Type safety is a core priority, with a strict policy against the use of 'any' in TypeScript code.

Structure / Sections Summary:
- Reason / Raw Concept: Defines the purpose of the documentation and the project flow.
- Narrative: Outlines the high-level structure, dependencies (Convex, Inngest, Next.js), and highlights.
- Facts: Details the agent-based development framework, including delegation protocols, team composition, coordination patterns, and specific agent responsibilities.

Notable Entities, Patterns, or Decisions:
- Entities: Agent Organizer, backend-architect, security-auditor, typescript-pro.
- Coordination Patterns: Sequential, Parallel, Validation, and Iterative.
- MCP Servers: Recommended use of sequential-thinking, context7, magic 21st-dev, and playwright.
- Decisions: Mandatory delegation to the agent-organizer for all code generation, refactoring, and planning; implementation of a follow-up decision tree based on task complexity.