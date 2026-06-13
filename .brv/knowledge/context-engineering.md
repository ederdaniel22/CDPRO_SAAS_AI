# Context Engineering: Metodologia Completa

## O que e Context Engineering
"Context Engineering e 10x melhor que prompt engineering e 100x melhor que vibe coding."
Falhas de agentes nao sao falhas do modelo, sao falhas de contexto.

## Workflow Central: INITIAL.md -> generate-prp -> execute-prp

### 1. INITIAL.md - Contrato da Feature
Template obrigatorio com 4 secoes:
- FEATURE: descricao especifica. Ex: "async web scraper com BeautifulSoup que extrai dados de e-commerce, trata rate limiting e salva em PostgreSQL"
- EXAMPLES: arquivos na pasta examples/ com explicacao de COMO usa-los (nao copiar, usar como padrao)
- DOCUMENTATION: URLs de docs de APIs, bibliotecas, MCP servers
- OTHER CONSIDERATIONS: gotchas, requisitos especificos, erros comuns de AI

### 2. /generate-prp - Gera Blueprint Tecnico
Processo que o agente executa:
1. Research Phase: analisa codebase por padroes similares, identifica convencoes
2. Documentation Gathering: busca docs externas, inclui URLs especificas, quirks de bibliotecas
3. Blueprint Creation: cria plano passo-a-passo com validation gates
4. Quality Check: pontua confianca 1-10, meta e 9 ou mais
Salva em: PRPs/{feature-name}.md

### 3. /execute-prp - Implementa a Feature
1. Load Context: le o PRP inteiro
2. Plan: cria lista de tarefas com TodoWrite
3. Execute: implementa cada componente
4. Validate: roda testes e linting
5. Iterate: corrige problemas encontrados
6. Complete: garante todos os criterios atendidos

## PRP Template - Estrutura Completa
- Goal: o que construir, end state especifico
- Why: valor de negocio, integracao, problemas resolvidos
- What: comportamento visivel ao usuario + requisitos tecnicos
- Success Criteria: checkboxes mensuraveis
- All Needed Context: urls de docs, arquivos de exemplo, gotchas conhecidos, codebase tree atual e desejado
- Implementation Blueprint: data models, lista de tasks em yaml, pseudocodigo por task, integration points
- Validation Loop:
  Level 1: Syntax and Style - ruff/eslint/tsc
  Level 2: Unit Tests - pytest/jest - happy path, edge case, failure case
  Level 3: Integration Test - curl/playwright
- Final Validation Checklist: todos os gates devem passar
- Anti-Patterns: lista do que NAO fazer
- Confidence Score: 1-10

## Anti-patterns Universais
- Nao criar novos padroes quando existentes funcionam
- Nao pular validacao porque parece que deve funcionar
- Nao ignorar testes falhando, corrigi-los
- Nao usar sync em contexto async
- Nao hardcodar valores que devem ser config
- Nao fazer catch generico de excecoes

## Estrutura de Arquivos Padrao do Projeto
- CLAUDE.md: regras globais do AI assistant
- PLANNING.md: arquitetura e decisoes tecnicas
- TASK.md: tarefa atual e progresso
- INITIAL.md: descricao da feature a implementar
- PRPs/: blueprints tecnicos gerados
- examples/: exemplos de codigo para referencia
