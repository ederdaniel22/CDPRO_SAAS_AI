# 🚗 EduCar — SAAS AI Workspace

> Consultor Automotivo Digital com IA — desenvolvido em 8 semanas com Context Engineering e Sub-agents.

---

## 📌 Sobre o Projeto

**EduCar** é um SAAS de consultoria automotiva digital potencializado por IA, construído com uma stack moderna e metodologia rigorosa de desenvolvimento assistido por AI.

| | |
|---|---|
| **Stack** | Next.js 16, TypeScript strict, TailwindCSS, Shadcn/UI |
| **Auth** | Clerk |
| **Backend/DB** | Convex (real-time, serverless) |
| **Workflows** | Inngest (durable execution) |
| **AI** | OpenAI GPT-4 + Claude |
| **Pagamentos** | Stripe |

---

## 📁 Estrutura do Workspace

```
SAAS_AI/
├── ORCHESTRATOR.md                         # Documento mestre: roadmap e decisões
├── CLAUDE.md                               # Regras globais do AI assistant
├── README.md                               # Este arquivo
│
├── 📚 context-engineering-intro/           # Metodologia de desenvolvimento com AI
├── 🤖 claude-code-sub-agents/              # Catálogo de 33 sub-agentes especializados
├── 🎙️ ai-podcast-saas-nextjs-16.../        # Blueprint arquitetural de referência
└── 🧠 .brv/                                # Base de conhecimento ByteRover
```

---

## 🧠 Metodologia de Trabalho

Este workspace adota duas metodologias complementares para garantir qualidade e velocidade no desenvolvimento.

### 1. Context Engineering

> "Context Engineering é 10x melhor que prompt engineering e 100x melhor que vibe coding."

O fluxo obrigatório para qualquer feature:

```
INITIAL.md  →  /generate-prp  →  /execute-prp
```

| Etapa | Arquivo | Descrição |
|---|---|---|
| **1. Definir** | `INITIAL.md` | Feature, Examples, Documentation, Considerations |
| **2. Blueprint** | `PRPs/{feature}.md` | Plano técnico completo com validation gates |
| **3. Implementar** | — | Execução com loops de validação |

**PRP inclui obrigatoriamente:**
- Goal, Why, What com Success Criteria mensuráveis
- All Needed Context (docs, exemplos, gotchas)
- Implementation Blueprint com pseudocódigo
- Validation Loop: Syntax → Unit Tests → Integration
- Confidence Score (meta: 9+/10)

### 2. Sub-agents com Agent Organizer

33 agentes especializados organizados pelo **Agent Organizer** como maestro:

| Categoria | Agentes |
|---|---|
| **Frontend** | `nextjs-pro`, `react-pro`, `ui-designer`, `ux-designer` |
| **Backend** | `backend-architect`, `typescript-pro`, `full-stack-developer` |
| **Qualidade** | `code-reviewer-pro`, `test-automator`, `debugger` |
| **AI/Data** | `ai-engineer`, `database-optimizer`, `prompt-engineer` |
| **Segurança** | `security-auditor` |
| **Infra** | `cloud-architect`, `deployment-engineer`, `performance-engineer` |

**Protocolo de Dispatch:**
- Tarefas não-triviais → delegar ao `agent-organizer`
- Follow-up simples → responder direto
- Follow-up moderado → subset anterior (máx 3 agentes)
- Follow-up complexo → re-rodar `agent-organizer`

---

## 📅 Roadmap de 8 Semanas

```
Fase 1 (S1-S2): Fundação        → Setup, Auth, Schema, Webhooks
Fase 2 (S3-S4): Core Features   → Agente AI, Dashboard, MVP
Fase 3 (S5-S6): Produto         → UI/UX, Landing Page, Stripe
Fase 4 (S7-S8): Lançamento      → Testes E2E, Security, LAUNCH
```

Detalhes completos em [`ORCHESTRATOR.md`](./ORCHESTRATOR.md).

---

## 🧠 Knowledge Base (ByteRover)

O conhecimento do projeto é gerenciado pelo ByteRover CLI (`brv`):

```bash
# Instalar
npm install -g byterover-cli

# Configurar provider LLM (gratuito)
brv providers connect byterover

# Consultar conhecimento
brv query "como implementar autenticação com Clerk"

# Salvar conhecimento
brv curate "padrão de autenticação utilizado" -f src/middleware/auth.ts
```

Arquivos de conhecimento base em `.brv/knowledge/`:
- `context-engineering.md` — metodologia de PRPs
- `sub-agents.md` — catálogo e protocolo de sub-agents

---

## 📋 Como Começar uma Feature

1. Criar `INITIAL.md` com Feature, Examples, Documentation, Considerations
2. Rodar `/generate-prp` para gerar o blueprint técnico
3. Validar Confidence Score (≥ 9) no PRP gerado
4. Rodar `/execute-prp` e seguir os validation gates
5. Após implementar: `brv curate` para salvar padrões aprendidos

---

## 🔗 Repositório

[github.com/ederdaniel22/CDPRO_SAAS_AI](https://github.com/ederdaniel22/CDPRO_SAAS_AI)
