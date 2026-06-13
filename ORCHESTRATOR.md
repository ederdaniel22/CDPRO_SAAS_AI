# 🤖 Orquestrador do Projeto SAAS AI

Este documento serve como o **Agente Central de Gestão** para o desenvolvimento do nosso SAAS em 8 semanas. Ele deve ser atualizado constantemente para refletir o progresso, decisões e próximas tarefas.

**Data de Início:** 04/12/2025
**Data Alvo de Lançamento:** 29/01/2026 (Aprox. 8 semanas)

---

## 🎯 Objetivo Principal
Construir e lançar o **EduCar** - Consultor Automotivo Digital com IA - utilizando **Next.js 16, Convex, Inngest, Clerk e Agentes AI** dentro de um ciclo rigoroso de 8 semanas.

## 📁 Estrutura do Projeto
```
d:/CDPRO/AI_CODE_PRO/SAAS_AI/
├── ORCHESTRATOR.md                          # Este arquivo (visão macro)
├── CLAUDE.md                                # Regras globais do AI assistant
│
├── 📚 context-engineering-intro/            # METODOLOGIA DE TRABALHO COM AI
│   ├── README.md                            # Guia de Context Engineering
│   ├── CLAUDE.md                            # Regras do projeto de aprendizado
│   ├── INITIAL.md                           # Template de contrato de feature
│   ├── INITIAL_EXAMPLE.md                   # Exemplo preenchido de INITIAL.md
│   ├── PRPs/
│   │   ├── templates/prp_base.md            # Template base de PRP
│   │   └── EXAMPLE_multi_agent_prp.md       # Exemplo completo de PRP
│   └── use-cases/
│       ├── agent-factory-with-subagents/    # Fábrica de AI agents com 6 fases
│       └── ai-coding-workflows-foundation/  # Framework 3 fases: Plan/Implement/Validate
│
├── 🤖 claude-code-sub-agents/               # CATÁLOGO DE 33 SUB-AGENTES
│   ├── README.md                            # Visão geral e protocolo de uso
│   ├── CLAUDE.md                            # Protocolo de Dispatch (Agent Organizer)
│   └── agents/
│       ├── agent-organizer.md               # Maestro de orquestração
│       ├── development/                     # nextjs-pro, typescript-pro, backend-architect...
│       ├── quality-testing/                 # code-reviewer-pro, security-auditor...
│       ├── data-ai/                         # ai-engineer, database-optimizer...
│       ├── infrastructure/                  # cloud-architect, deployment-engineer...
│       ├── security/                        # security-auditor
│       └── business/                        # product-manager, api-documenter...
│
├── 🎙️ ai-podcast-saas-nextjs-16.../         # BLUEPRINT ARQUITETURAL (referência)
│   └── (Next.js + Convex + Inngest + Clerk + Stripe em produção)
│
└── 🧠 .brv/                                 # BASE DE CONHECIMENTO (ByteRover)
    ├── context-tree/                        # Conhecimento curado pelo brv
    └── knowledge/                           # Arquivos prontos para brv curate
        ├── context-engineering.md
        └── sub-agents.md
```

## 🛠️ Stack Tecnológica (Definida)
- **Framework**: Next.js 16 (App Router)
- **Linguagem**: TypeScript (strict mode)
- **Estilização**: TailwindCSS + Shadcn/UI
- **Autenticação**: Clerk
- **Backend/DB**: Convex (real-time, serverless)
- **Orquestração**: Inngest (workflows duráveis)
- **AI**: OpenAI GPT-4 (parsing) + Claude (análise)
- **Pagamentos**: Stripe

---

## 📅 Roadmap de 8 Semanas
> ✅ **STATUS: ATIVO - EDUCAR**
> Roadmap detalhado disponível em `educar/PRP_MANAGER.md`

### 🏗️ Fase 1: Fundação (Semanas 1-2)
*Foco: Infraestrutura sólida, autenticação e esquema de dados.*

#### Semana 1: Setup e Auth
- [ ] Inicializar projeto e limpar boilerplate.
- [ ] Configurar **Clerk** para autenticação (Login/Signup/Proteção de rotas).
- [ ] Configurar **Inngest** localmente e painel de dev.
- [ ] Definir estrutura de pastas do Next.js 16.
- [ ] Instalar componentes base UI (Shadcn).

#### Semana 2: Dados e Backend Base
- [ ] Definir Schema do Banco de Dados.
- [ ] Configurar conexão com DB (ORM).
- [ ] Criar endpoints de API base.
- [ ] Criar estrutura básica de webhooks (Clerk -> DB Sync).

### 🚀 Fase 2: Core Features (Semanas 3-4)
*Foco: O "SaaS" em si. A funcionalidade principal pela qual o usuário paga.*

#### Semana 3: O Coração do Agente AI
- [ ] Implementar lógica do Agente AI.
- [ ] Integração com LLM APIs.
- [ ] Fluxos de trabalho assíncronos com Inngest.

#### Semana 4: Funcionalidades de Usuário (MVP)
- [ ] Dashboard do usuário.
- [ ] Criação/Gestão de recursos do SAAS.
- [ ] Feedback visual de tarefas longas.

### 🎨 Fase 3: Produto e Monetização (Semanas 5-6)
*Foco: Transformar o MVP em um produto vendável.*

#### Semana 5: UI/UX e Refinamento
- [ ] Melhorar UX do Dashboard.
- [ ] Landing Page inicial.
- [ ] Onboarding de usuário.

#### Semana 6: Monetização
- [ ] Integração de Pagamentos (Stripe/LemonSqueezy).
- [ ] Webhooks de pagamento.
- [ ] Gating de funcionalidades (Free vs Pro).

### 🛡️ Fase 4: Polimento e Lançamento (Semanas 7-8)
*Foco: Estabilidade, segurança e go-to-market.*

#### Semana 7: Testes e Otimização
- [ ] Testes E2E e Unitários críticos.
- [ ] Otimização de performance (Vercel Analytics).
- [ ] Review de Segurança (Risco de injeção, proteção de rotas).

#### Semana 8: Lançamento
- [ ] Setup de produção (Domínio, SSL, Variáveis de ambiente).
- [ ] Documentação final.
- [ ] **LAUNCH DAY**.

---

## 📋 Status Atual: SEMANA 1

### Tarefas Imediatas (To-Do)
- [ ] **[SETUP]** Analisar estrutura do projeto atual em `ai-podcast-saas...`.
- [ ] **[DOCS]** Definir claramente a "Ideia do Produto" (O que o agente faz?).
- [ ] **[TECH]** Validar funcionamento do ambiente local.

### Em Progresso
- [x] Criação do Agente Orquestrador (`ORCHESTRATOR.md`).

### Bloqueios / Riscos
- [ ] Definir qual DB será usado.
- [ ] Definir provedor de AI.

---

## 🧠 Memória de Decisões Técnicas
*Registre aqui grandes decisões arquiteturais para não esquecermos o "porquê".*

- **Decisão 1**: Uso do `ORCHESTRATOR.md` para centralizar a gestão macro do projeto.
