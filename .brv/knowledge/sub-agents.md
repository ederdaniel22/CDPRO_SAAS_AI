# Sub-agents: Catalogo e Protocolo de Orquestracao

## Agent Organizer - Maestro do Sistema
Papel: Analista estrategico e delegador. NAO implementa codigo.
Analisa o projeto, detecta a stack, forma equipes de 3-4 agentes especializados e planeja o workflow.

Output obrigatorio do Agent Organizer:
1. Project Analysis: stack, padroes arquiteturais, requisitos
2. Configured Agent Team: agentes selecionados com justificativa
3. Delegation Strategy: sequencia de execucao, pontos criticos, criterios de sucesso

Principio: Equipes focadas de 3 agentes para tarefas comuns; equipes maiores so para projetos multi-dominio complexos.

## Catalogo de 33 Sub-agentes

### Desenvolvimento Frontend e UI
- frontend-developer: React, layouts responsivos, state management client-side
- ui-designer: Design visual, sistemas de design, interfaces intuitivas
- ux-designer: UX, acessibilidade, user research, interaction design
- react-pro [modelo: sonnet]: Hooks avancados, performance, Context API, padroes modernos
- nextjs-pro [modelo: sonnet]: SSR, SSG, ISR, App Router, API routes, SEO, full-stack React

### Backend e Arquitetura
- backend-architect [modelo: sonnet]: APIs REST, GraphQL, gRPC, microservicos, schema de DB, seguranca
  Output estruturado: Executive Summary -> Architecture -> API Contracts -> Data Schema -> Tech Stack Rationale -> Key Considerations
- full-stack-developer: End-to-end, integracao UI, DB, API

### Linguagens Especializadas
- typescript-pro [modelo: sonnet]: Generics, tipos condicionais, strict mode, tooling tsconfig e bundlers
  Filosofia: type safety acima de tudo, "any" e ultimo recurso
- python-pro: Django, FastAPI, async, Pydantic, processamento de dados
- golang-pro: Goroutines, channels, microservicos, CLIs

### Plataformas
- mobile-developer: React Native, Flutter, integracoes nativas
- electron-pro: Desktop apps cross-platform

### Developer Experience
- dx-optimizer: Tooling, build systems, workflows de dev
- legacy-modernizer: Refactoring, migracao gradual para arquiteturas modernas

### Infraestrutura e Cloud
- cloud-architect: AWS, Azure, GCP, otimizacao de custos, cloud-native
- deployment-engineer: CI/CD, Docker, Kubernetes, automacao
- performance-engineer: Analise de bottlenecks, caching, otimizacao
- devops-incident-responder: Analise de logs, falhas de deploy, debugging de producao
- incident-responder: Gestao de crises, resposta a outages criticos

### Qualidade e Testes
- code-reviewer-pro [modelo: haiku]: Review estruturado: Critical Issues, Warnings, Suggestions. Foco: security, DRY, SRP, performance
- architect-reviewer: Consistencia arquitetural, aderencia a padroes
- qa-expert: Estrategia de QA, processos de qualidade
- test-automator: Unit, integration, E2E tests
- debugger: Analise de erros, investigacao de falhas

### Data e AI
- ai-engineer [modelo: sonnet]: LLM apps, RAG systems, pipelines de prompts, vector databases, agentic workflows
  Output: codigo pronto para producao, prompt templates, vector DB config, estrategia de deploy
- ml-engineer: ML pipelines, model serving, feature engineering
- data-engineer: ETL, data warehouses, streaming
- data-scientist: SQL avancado, BigQuery, analise de dados
- database-optimizer: Query optimization, indexing, migrations
- postgres-pro: PostgreSQL avancado
- graphql-architect: GraphQL schemas, federation
- prompt-engineer: Otimizacao de prompts para LLMs

### Seguranca
- security-auditor [modelo: sonnet]: OWASP Top 10, NIST, ISO 27001, JWT, OAuth2, SAML review, pen testing simulado
  Output: relatorio com severity Critical/High/Medium/Low, steps to reproduce, remediation code

### Business e Documentacao
- product-manager: Roadmaps, analise de mercado
- api-documenter: OpenAPI, Swagger, developer docs
- documentation-expert: Technical writing, knowledge bases

## Protocolo de Dispatch - CLAUDE.md
Delegacao ao agent-organizer e OBRIGATORIA para:
- Geracao de codigo novo
- Refactoring
- Debugging alem de syntax errors
- Analise ou explicacao de projeto
- Novas features
- Escrita de testes
- Documentacao
- Planejamento e estrategia

## Follow-up Decision Tree
- Simples: clarificacao ou minor fix -> responder direto
- Moderado: mesmo dominio, refinamento -> usar subset dos agentes anteriores, maximo 3
- Complexo: novo dominio ou mudanca de escopo -> re-rodar agent-organizer

## Padroes de Coordenacao
- Sequential: architect -> implement -> test -> review
- Parallel: performance-engineer + database-optimizer quando independentes
- Validation: primary-agent -> security-auditor
- Iterative: review -> refine -> validate

## MCP Servers Recomendados para Agentes
- sequential-thinking: raciocinio multi-step para decisoes complexas
- context7: documentacao atualizada de frameworks
- magic 21st-dev: geracao de componentes UI
- playwright: automacao de testes E2E
