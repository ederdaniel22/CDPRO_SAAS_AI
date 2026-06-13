# CLAUDE.md — Regras Globais do Workspace SAAS AI

## Projeto
- **Nome**: EduCar — Consultor Automotivo Digital com IA
- **Roadmap**: 8 semanas (detalhes em `ORCHESTRATOR.md`)
- **Stack**: Next.js 16, TypeScript strict, TailwindCSS, Shadcn/UI, Clerk, Convex, Inngest, OpenAI/Claude, Stripe

## Estrutura do Workspace
- `context-engineering-intro/` — Metodologia de trabalho: INITIAL.md → generate-prp → execute-prp
- `claude-code-sub-agents/` — Catálogo de 33 sub-agentes especializados + protocolo de dispatch
- `ai-podcast-saas-nextjs-16.../` — Blueprint arquitetural de referência (NÃO é o projeto EduCar)
- `.brv/` — Base de conhecimento ByteRover local

## Metodologia Obrigatória

### Context Engineering (INITIAL.md → PRP → Execute)
1. Toda feature começa com um `INITIAL.md` claro (Feature, Examples, Documentation, Considerations)
2. Gerar PRP com `/generate-prp` antes de implementar qualquer coisa
3. Executar com `/execute-prp` seguindo os validation gates do PRP
4. PRP deve ter Confidence Score de 9+ antes de executar

### Sub-agents (Protocolo de Dispatch)
- Tarefas não-triviais SEMPRE delegadas ao `agent-organizer`
- Gatilhos obrigatórios: geração de código, refactoring, debugging, análise, novas features, testes, documentação
- Follow-up simples (clarificação, minor fix) → responder direto
- Follow-up moderado → subset de agentes anteriores (máx 3)
- Follow-up complexo (novo domínio) → re-rodar agent-organizer

## Regras de Código
- Arquivos com no máximo 500 linhas
- Organização modular, uma responsabilidade por módulo
- TypeScript strict — `any` é proibido
- Testes obrigatórios: happy path, edge case, failure case
- Nunca deletar ou sobrescrever código sem instrução explícita
- Nunca assumir contexto ausente — perguntar se necessário

## ByteRover MCP

### `byterover-store-knowledge` — usar SEMPRE ao:
- Aprender novos padrões, APIs ou decisões arquiteturais
- Encontrar soluções de bugs ou técnicas de debugging
- Completar qualquer tarefa ou implementação significativa

### `byterover-retrieve-knowledge` — usar SEMPRE ao:
- Iniciar qualquer tarefa nova para reunir contexto relevante
- Antes de decisões arquiteturais para entender padrões existentes
- Ao debugar problemas para verificar soluções anteriores
- Trabalhar com partes desconhecidas do codebase
