# One-Pagers: 10 Ideias de SaaS Multi-Agente — Perfil B2C Brasil

> Stack base: Next.js 16 · TypeScript · Convex · Inngest · Claude Opus · WhatsApp · Stripe

---

## #1 — DEFENSOR
### Superapp de Direitos e Finanças do Brasileiro

**O Problema**
O brasileiro perde bilhões por ano em direitos não exercidos: tarifas bancárias indevidas, negativas de plano, rescisões erradas, contratos abusivos. Não é falta de direito — é falta de tempo, conhecimento e execução. Um único ponto de entrada que resolve qualquer dor financeiro-jurídica-saúde, executando tudo autonomamente, não existe.

**Mercado**
- TAM: 160M brasileiros adultos com ao menos um problema jurídico/financeiro/saúde por ano
- SAM: 40M no segmento C/B digital com smartphone e disposição a pagar por conveniência
- SOM (12 meses): 20.000 usuários pagantes = R$40k MRR (@R$2 CAC, 3 créditos/mês)

**Arquitetura de Agentes**
| Agente | Responsabilidade |
|--------|-----------------|
| `TriagemAgent` | Classifica o problema (saúde/financeiro/jurídico), monta plano de ação e prioridade |
| `InvestigadorAgent` | Pesquisa normas BACEN/ANS/CLT aplicáveis, busca jurisprudência do TJ do estado |
| `ExecutorAgent` | Computer-use: acessa Consumidor.gov, e-Procon, ANS, BACEN NBS, JEC portais |
| `NegociadorAgent` | Redige e-mails e WhatsApp para empresas, interpreta respostas, escala se necessário |
| `MonitorAgent` | Acompanha prazos legais (48h ANS, 5 dias BACEN, 30 dias Procon), notifica usuário |
| `OrchestratorAgent` | Coordena os demais via Inngest workflows, persiste estado em Convex |

**Integrações Técnicas**
- Consumidor.gov.br — scraping + formulário automatizado
- Portal BACEN NBS (sistema de ouvidorias) — API oficial disponível
- Portal e-Procon (varia por estado) — scraping por estado
- Sistema ANS — protocolo via portal da ANS
- JEC Digital — varia por TJ, priorizar SP/RJ/MG (80% do volume)
- WhatsApp Business API (Evolution API ou Twilio) — canal principal
- Claude Opus — raciocínio jurídico, redação de peças
- Convex — persistência de estado de missões
- Inngest — orquestração de workflows assíncronos

**Go-to-Market (primeiros 100 clientes)**
1. TikTok/Reels: "O agente que faz seu banco te devolver dinheiro em 48h" — demo ao vivo
2. Grupos de WhatsApp e Facebook de consumidores lesados (Reclame Aqui comunidade)
3. Parceria com influenciadores de finanças pessoais (faixa 100k seguidores)
4. SEO: "como reclamar no consumidor.gov", "como contestar negativa de plano"

**Riscos**
| Risco | Probabilidade | Mitigação |
|-------|--------------|-----------|
| OAB alegar exercício ilegal da advocacia | Alta | Posicionar como "assistente de autodefesa do consumidor" — usuário é o autor, agente é ferramenta |
| Portais gov mudarem layout (scraping quebra) | Alta | Camada de abstração com retry + fallback para instruções manuais ao usuário |
| LGPD — dados sensíveis de saúde e financeiros | Média | Criptografia E2E, DPA robusto, consentimento granular |

**KPIs 90 dias**
- 500 missões abertas
- Taxa de resolução > 40% (problema resolvido sem escalar)
- NPS > 70
- CAC < R$25
- Churn mensal < 15%

**Score Geral: 9.2/10**
Maior potencial de longo prazo. Maior complexidade de MVP. Risco regulatório gerenciável com posicionamento correto.

---

## #2 — AGENTE RESCISÃO
### Defensor de Direitos Trabalhistas

**O Problema**
No Brasil, 8 milhões de vínculos são rescindidos por ano. Estudos do TST indicam que 60–70% das rescisões têm algum erro de cálculo — férias proporcionais erradas, multa FGTS incorreta, aviso prévio indenizado mal calculado. A maioria dos trabalhadores não tem como verificar e perde em média R$800–3.000 por rescisão.

**Mercado**
- TAM: 8M rescisões/ano × R$1.500 média de direito não recebido = R$12B/ano desperdiçado
- SAM: 3M rescisões com potencial de contestação digital (CLT, carteira assinada, acesso a smartphone)
- SOM (12 meses): 15.000 análises = R$450k receita acumulada

**Arquitetura de Agentes**
| Agente | Responsabilidade |
|--------|-----------------|
| `DocumentReaderAgent` | OCR + extração de dados: TRCT, holerites, carteira, avisos |
| `CltCalculatorAgent` | Calcula rescisão correta: FGTS+40%, férias+1/3, 13º, aviso, PLR, horas extras, DSR |
| `DivergenceAgent` | Compara pago vs. devido, gera laudo de diferença com memória de cálculo |
| `LegalDrafterAgent` | Redige carta ao RH, reclamação pré-processual, petição JEC/TRT |
| `FilingAgent` | Computer-use: protocola no PJe-JT (portal do TRT), gera número de protocolo |
| `MonitorAgent` | Acompanha movimentação processual, notifica via WhatsApp |

**Integrações Técnicas**
- OCR: Claude Vision para ler documentos enviados por WhatsApp/upload
- CAGED/eSocial: verificar vínculos do trabalhador (API gov.br)
- FGTS Digital: verificar saldo e depósitos (app gov.br automação)
- PJe-JT (TRTs): protocolo de reclamação trabalhista — scraping por região (priorizar TRT2-SP, TRT1-RJ, TRT3-MG)
- Tabela INSS/IRRF atualizada: API própria com tabelas mensais para cálculo correto
- WhatsApp: envio de documentos + atualizações de processo

**Go-to-Market**
1. SEO agressivo: "calcular rescisão trabalhista", "FGTS correto demissão sem justa causa"
2. Parceria com sindicatos — posicionar como ferramenta de benefício para filiados
3. LinkedIn: conteúdo educacional sobre direitos na demissão (viraliza em camadas C/D)
4. Anúncio Google: capturar busca no momento da demissão (intenção máxima)

**Riscos**
| Risco | Probabilidade | Mitigação |
|-------|--------------|-----------|
| OAB: prática de advocacia sem OAB | Alta | Usuário protocola pessoalmente; agente prepara os documentos — modelo de "assistência jurídica" já validado por legaltech brasileiras |
| Erro de cálculo causa prejuízo ao usuário | Média | Disclaimer claro + revisão humana opcional por parceiro advogado (modelo marketplace) |
| Empregador não responde / processo longo | Baixa | Expectativa bem comunicada; produto entrega o protocolo, não o resultado |

**KPIs 90 dias**
- 300 análises realizadas
- Diferença média encontrada > R$600 (valida proposta de valor)
- Conversão de análise → protocolo > 30%
- Receita mês 3 > R$8.000
- NPS > 75

**Score Geral: 8.8/10**
MVP mais rápido (8 semanas). Alta urgência do usuário. Padrão de agente documentado que escala para outros módulos.

---

## #3 — ANS FIGHTER
### Agente Anti-Negativa de Plano de Saúde

**O Problema**
Planos de saúde negam procedimentos cobertos diariamente. A ANS recebeu 4,2 milhões de reclamações em 2023. 72% dos recursos com embasamento técnico são deferidos — mas menos de 10% dos beneficiários entram com recurso. Barreira: processo burocrático, prazo de 48h (urgência) que a maioria não conhece, e necessidade de laudo médico correto.

**Mercado**
- TAM: 50M beneficiários de planos privados no Brasil
- SAM: 15M com ao menos uma negativa/ano que buscariam solução digital
- SOM (12 meses): 8.000 recursos = R$400k receita

**Arquitetura de Agentes**
| Agente | Responsabilidade |
|--------|-----------------|
| `ClassificadorAgent` | Lê carta de negativa, extrai código TUSS do procedimento, classifica urgência/eletivo |
| `RolANSAgent` | Verifica se procedimento está no rol obrigatório (ANS 2024), identifica enquadramento |
| `JurisprudenciaAgent` | Busca decisões do TJ do estado do usuário com procedimento similar + prazo de resposta esperado |
| `RedatorAgent` | Redige recurso administrativo ao plano com embasamento TUSS + ANS + jurisprudência |
| `ProtocoladorAgent` | Computer-use: protocola no portal do plano + sistema da ANS simultaneamente |
| `EscaladorAgent` | Se sem resposta no prazo, gera petição JEC e instrui protocolo físico |
| `MonitorAgent` | Monitora prazo (48h urgência / 10d eletivo), notifica usuário e médico |

**Integrações Técnicas**
- Rol ANS 2024: dataset local atualizado + webhook para atualizações (ANS publica alterações)
- Portal ANS (Espaço do Consumidor): scraping + formulário de reclamação
- Portais dos 10 maiores planos (Unimed, Amil, Bradesco Saúde, SulAmérica, Notre Dame): scraping individual
- TJ APIs: JusBrasil API ou scraping TJ por estado para jurisprudência ANS
- Claude Vision: leitura de cartas de negativa em PDF/foto
- WhatsApp: canal de envio da negativa e updates

**Go-to-Market**
1. Conteúdo viral: "Meu plano negou. Fiz isso e liberou em 36h" — cases reais no TikTok/Instagram
2. Parceria com médicos e clínicas: quando plano nega, médico manda paciente para o Agente
3. SEO: "recurso negativa plano de saúde", "ANS reclamação procedimento negado"
4. Grupos de apoio a pacientes crônicos (oncologia, cardiologia) — alta recorrência

**Riscos**
| Risco | Probabilidade | Mitigação |
|-------|--------------|-----------|
| Planos mudarem portais com frequência | Alta | Abstração de scraping + fallback para guia passo-a-passo ao usuário |
| Usuário precisar de laudo médico que não tem | Média | Agente instrui o que pedir ao médico + template de solicitação de laudo |
| Dano por delay (emergência médica) | Baixa | Escalonamento automático para emergência + disclaimer legal claro |

**KPIs 90 dias**
- 200 negativas contestadas
- Taxa de deferimento > 50% (esperado: 60-70% com bom embasamento)
- NPS > 80 (altíssima gratidão quando o plano cede)
- Receita mês 3 > R$10.000
- Viralização orgânica: > 30% dos clientes via indicação

**Score Geral: 9.0/10**
Alto NPS esperado (produto que "salva vidas"). Nicho urgente e emocional. Viralização natural. Risco técnico gerenciável.

---

## #4 — OPEN FINANCE NINJA
### Agente de Otimização Financeira Ativa

**O Problema**
O Open Banking brasileiro (Open Finance 2.0) permite que qualquer pessoa compartilhe seus dados bancários entre instituições — mas nenhum produto realmente EXECUTA otimizações em nome do usuário. Apps como Guiabolso e Organizze só exibem dados. O brasileiro paga em média R$1.200/ano em tarifas desnecessárias e taxas de crédito 40% acima do necessário.

**Mercado**
- TAM: 130M contas bancárias ativas no Brasil
- SAM: 35M usuários Open Banking ativos (crescimento de 300% desde 2023)
- SOM (12 meses): 10.000 usuários ativos = R$99k MRR

**Arquitetura de Agentes**
| Agente | Responsabilidade |
|--------|-----------------|
| `OpenBankingAgent` | Conecta via APIs Open Finance, coleta extratos, taxas, produtos contratados |
| `AnomalyDetectorAgent` | Identifica tarifas indevidas, cobranças duplicadas, seguros não solicitados |
| `BenchmarkAgent` | Compara taxas do usuário com melhores ofertas do mercado (ranking BACEN) |
| `NegociadorAgent` | Redige e envia solicitações aos bancos: cancelamento, portabilidade de crédito, renegociação |
| `ExecutorAgent` | Computer-use: acessa internet banking para portabilidade, cancela produtos via portal |
| `MonitorAgent` | Monitora economia gerada mês a mês, alerta para novas oportunidades |

**Integrações Técnicas**
- Open Finance Brasil APIs (BACEN): consentimento OAuth, extrato, produtos, taxas — todas regulamentadas e documentadas
- API BACEN: taxas médias de crédito por tipo e banco (dataset público)
- Bancos principais: APIs Open Finance Bradesco, Itaú, BB, Caixa, Nubank, Inter
- Pluggy ou Belvo: agregadores de dados financeiros como fallback
- Computer-use: internet banking de cada banco para ações que não têm API
- Stripe: cobrança de R$9,90/mês + R$4,90/ação

**Go-to-Market**
1. "Quanto você paga de tarifa sem saber?" — quiz viral que mostra a estimativa gratuita antes de converter
2. Parceria com apps de finanças pessoais (integração) como canal de distribuição
3. Conteúdo no YouTube Shorts mostrando economia real de usuários beta
4. Influenciadores de finanças pessoais (Nathalia Arcuri, Me Poupe) — produto muito "content-friendly"

**Riscos**
| Risco | Probabilidade | Mitigação |
|-------|--------------|-----------|
| Bancos bloquearem automações (rate limiting, CAPTCHAs) | Alta | Open Finance APIs são obrigatórias por regulamento BACEN — não podem bloquear |
| Usuário revogar consentimento e perder histórico | Baixa | Dados persistidos em Convex + workflow de renovação de consentimento |
| Regulação BACEN sobre agentes que "agem em nome" do usuário | Média | Monitorar Resolução BACEN 4949/2021 — escopo de consentimento autoriza ações limitadas |

**KPIs 90 dias**
- 500 conexões Open Finance ativas
- Economia média identificada > R$800/usuário/ano
- Taxa de conversão free→pago > 25%
- Churn mensal < 8%
- Ação automatizada executada com sucesso > 70%

**Score Geral: 7.8/10**
Tecnicamente mais sofisticado. Regulação favorável. Monetização recorrente. Mas open finance ainda tem baixa adoção pela base B2C.

---

## #5 — HERANÇA AGORA
### Agente de Inventário e Partilha Extrajudicial

**O Problema**
Quando alguém morre no Brasil, a família enfrenta um processo de inventário que dura de 6 meses a 3 anos e custa R$15.000–80.000 em honorários advocatícios. O inventário extrajudicial (cartório) é mais rápido e barato — mas exige coordenação de múltiplos órgãos, certidões de 7 cartórios diferentes, cálculo de ITCMD estadual, e redação de escritura. Advogados cobram 6–10% do espólio por isso.

**Mercado**
- TAM: 1,3M óbitos/ano no Brasil × patrimônio médio R$180k = R$234B em espólios
- SAM: 400k inventários que poderiam ser extrajudiciais (sem litígio, herdeiros maiores)
- SOM (12 meses): 500 inventários = R$2,5M receita potencial

**Arquitetura de Agentes**
| Agente | Responsabilidade |
|--------|-----------------|
| `ColetorDadosAgent` | Coleta via WhatsApp: dados do falecido, herdeiros, documentos, bens declarados |
| `LocalizadorBensAgent` | Consulta BCB (Sisbajud), DETRAN, RGI, Receita Federal para mapear todo o patrimônio |
| `CalculadorITCMDAgent` | Calcula ITCMD por estado (27 legislações diferentes), gera DARE ou equivalente |
| `RedatorEscriturasAgent` | Redige minuta de escritura de inventário e formal de partilha |
| `CartorioCoordinatorAgent` | Instrui passo-a-passo quais certidões obter, em qual cartório, com qual prazo |
| `HerdeirosNotifierAgent` | Comunica cada herdeiro por WhatsApp sobre status, documentos pendentes, etapas |

**Integrações Técnicas**
- SISBAJUD/BACENJUD: consulta contas bancárias do falecido (via autorização judicial ou inventariante)
- DETRAN APIs (por estado): veículos no nome do falecido
- CNJ Cadastro Nacional de Bens: bem digital desde 2023
- Receita Federal e-CAC: IR pendente, CPF do falecido
- ITCMD: tabelas por estado (São Paulo: Lei 10.705/00, etc.) — dataset local
- Tabelionatos: comunicação via WhatsApp/e-mail com cartório designado pelo usuário

**Go-to-Market**
1. Funerária como canal: parceria para oferecer o serviço no momento do óbito (distribuição B2B2C)
2. SEO: "inventário de herança online", "como fazer inventário sem advogado", "ITCMD calcular"
3. Grupos de Facebook de inventário/herança (muito ativos — pessoas perdidas no processo)
4. Cartórios parceiros: oferecer leads pré-qualificados em troca de comissão

**Riscos**
| Risco | Probabilidade | Mitigação |
|-------|--------------|-----------|
| Conflito entre herdeiros torna extrajudicial impossível | Alta | Produto claramente para inventários consensuais; redireciona para advogado parceiro se litígio |
| Variação das 27 legislações estaduais de ITCMD | Alta | Módulo de ITCMD como dado estruturado atualizado manualmente + validação por estado |
| Cartório exigir presença física do inventariante | Média | Produto instrui sobre procuração eletrônica e quando presença é obrigatória |

**KPIs 90 dias**
- 30 inventários iniciados (alta complexidade — início menor)
- 15 inventários concluídos (escritura assinada)
- Ticket médio R$3.500
- NPS > 85 (alta gratidão, processo doloroso resolvido)
- Receita mês 3 > R$30.000

**Score Geral: 8.5/10**
Ticket altíssimo. Baixíssima concorrência digital. Demanda estável e previsível. Complexidade técnica de dados governamentais é o maior desafio.

---

## #6 — AGENTE INSS
### Especialista em Previdência Social

**O Problema**
O INSS tem 5 milhões de pedidos de benefício negados por ano. 80% dos indeferimentos são por erros burocráticos ou falta de documentação — não por falta de direito. A maioria dos segurados não sabe que tem direito a recurso (prazo de 30 dias), que pode pedir revisão de benefício, ou que erros no CNIS (cadastro de contribuições) são extremamente comuns e reduzem o benefício calculado.

**Mercado**
- TAM: 90M contribuintes ativos + aposentados/pensionistas
- SAM: 5M indeferimentos/ano + 8M com benefício subavaliado por erro no CNIS
- SOM (12 meses): 5.000 análises = R$500k receita

**Arquitetura de Agentes**
| Agente | Responsabilidade |
|--------|-----------------|
| `CNISAnalyzerAgent` | Lê extrato CNIS (PDF do Meu INSS), identifica lacunas, erros, vínculos não registrados |
| `BenefitCalculatorAgent` | Calcula melhor modalidade (por tempo/idade/especial), simula PBC, calcula DER ideal |
| `DocumentCheckerAgent` | Lista documentos necessários por tipo de benefício e verifica o que o usuário tem |
| `ProtocoladorAgent` | Computer-use: preenche requerimento no Meu INSS (gov.br), anexa documentos, gera protocolo |
| `RecursoAgent` | Em caso de indeferimento: redige recurso ao CRPS com embasamento legal e factual |
| `MonitorAgent` | Acompanha status no Meu INSS, notifica cada mudança via WhatsApp |

**Integrações Técnicas**
- Meu INSS (gov.br): login via gov.br OAuth + automação de formulários (computer-use)
- CNIS: extrato disponível no Meu INSS — download automatizado
- Tabela INSS 2024: salários de contribuição, fator previdenciário, RMI
- SIGEPE (servidor público): se aplicável
- Claude Vision: leitura de documentos físicos enviados por foto/WhatsApp

**Go-to-Market**
1. SEO: "calcular aposentadoria 2024", "INSS negou o que fazer", "revisar benefício INSS"
2. YouTube: canal de previdência (nicho muito forte no Brasil — Dra. Micheli, Aposentadoria Legal)
3. Parceria com contadores: muitos clientes de contador têm dúvida previdenciária
4. Grupos de Facebook: "INSS e Aposentadoria" (100k+ membros ativos)

**Riscos**
| Risco | Probabilidade | Mitigação |
|-------|--------------|-----------|
| gov.br implementar autenticação mais rígida (bloqueio de automação) | Alta | Computer-use com sessão real do usuário; usuário fornece credenciais gov.br de forma segura |
| Legislação previdenciária muda com frequência | Média | Módulo de regras como dado estruturado com atualização mensal automatizada |
| OAB / ANFIP alegarem exercício ilegal | Baixa | Representação administrativa não exige advogado pela lei — Art. 133 CF só obriga advogado em processo judicial |

**KPIs 90 dias**
- 200 análises de CNIS realizadas
- 80% dos usuários com ao menos um erro ou oportunidade identificada (valida proposta de valor)
- 40 protocolos via Meu INSS concluídos
- Receita mês 3 > R$12.000
- Taxa de aprovação de benefícios protocolados > 55%

**Score Geral: 8.3/10**
Mercado enorme, dor crônica, baixa digitalização dos concorrentes. Desafio técnico: automação do gov.br com CAPTCHAs e sessão OAuth.

---

## #7 — PRONTUÁRIO VIVO
### Agente de Navegação na Saúde

**O Problema**
Brasileiros têm exames espalhados em diferentes clínicas, hospitais e laboratórios, sem histórico unificado. Cada consulta começa do zero. Médicos decidem sem ver histórico completo. Pacientes crônicos gerenciam sozinhos datas de retorno, medicamentos, renovações de receita — e frequentemente perdem acompanhamentos críticos que evitariam internações.

**Mercado**
- TAM: 215M brasileiros com necessidade de saúde preventiva
- SAM: 50M usuários de plano + SUS que buscam organização digital de saúde
- SOM (12 meses): 8.000 assinantes = R$160k MRR

**Arquitetura de Agentes**
| Agente | Responsabilidade |
|--------|-----------------|
| `ExamReaderAgent` | Claude Vision: lê exames (PDF/foto), extrai valores estruturados, mapeia ao CID/LOINC |
| `HealthAnalyzerAgent` | Analisa tendências longitudinais, compara com valores de referência por idade/sexo |
| `PreventiveAlertAgent` | Gera calendário de exames preventivos por perfil (faixa etária, histórico, condições) |
| `SchedulerAgent` | Computer-use: agenda no portal do plano ou UBS municipal, preenche formulários |
| `MedicationManagerAgent` | Controla receitas, calcula vencimento, lembra renovações, envia ao médico via portal |
| `ContinuityAgent` | Prepara resumo de histórico para cada consulta, envia ao médico com antecedência |

**Integrações Técnicas**
- RNDS (Rede Nacional de Dados em Saúde): API gov para registros federais de saúde (disponível para parceiros)
- Portais de agendamento SUS: varia por município — priorizar capitais (São Paulo: SP156, Rio: Carioca Digital)
- Portais planos (top 5): agendamento automatizado via scraping
- Claude Vision: OCR de laudos, receitas, exames laboratoriais
- LOINC codes: mapeamento de exames para código universal
- LGPD: dados de saúde são categoria especial — DPA, criptografia AES-256, consentimento explícito

**Go-to-Market**
1. Pacientes crônicos como early adopters: diabetes, hipertensão, oncologia — altíssimo engajamento
2. Parceria com farmácias (Droga Raia, Ultrafarma): ponto de contato natural para renovação de receita
3. WhatsApp como canal de entrada: "Manda seu exame aqui e eu te explico o que significa"
4. Médicos como canal de distribuição: indicam o app para pacientes mal organizados

**Riscos**
| Risco | Probabilidade | Mitigação |
|-------|--------------|-----------|
| CFM alegar diagnóstico médico automatizado | Alta | Produto nunca diagnostica — "apresenta dados históricos" e "identifica valores fora da referência" com disclaimer |
| LGPD: dados de saúde como dado sensível | Alta | DPA robusto, minimização de dados, criptografia E2E, consentimento granular por tipo de dado |
| Usuário confiar no agente em vez do médico | Média | UX com reforço constante de "consulte seu médico" — agente é organizador, não médico |

**KPIs 90 dias**
- 300 prontuários criados
- 500 exames processados
- 80% dos usuários com pelo menos um alerta preventivo identificado
- Retenção 30 dias > 60%
- NPS > 70

**Score Geral: 7.5/10**
Alta recorrência e retenção potencial. Risco regulatório maior (saúde). LGPD é desafio sério. Mais adequado para fase 2 após validar agentes em nichos mais seguros.

---

## #8 — CONTRATO BLINDADO
### Agente Anti-Abuso Contratual

**O Problema**
Todo brasileiro assina contratos sem ler: aluguel, cartão, financiamento, plano de saúde, serviços de streaming, contratos de trabalho. Cláusulas abusivas são comuns e protegidas pelo CDC — mas identificá-las exige conhecimento jurídico que a maioria não tem. Erros de contrato custam caro: multas inesperadas, cláusulas de rescisão unilateral, foro de eleição desfavorável.

**Mercado**
- TAM: Cada brasileiro adulto assina ~3 contratos novos por ano
- SAM: 25M transações de alto valor com contratos (imóvel, veículo, plano, trabalho) por ano
- SOM (12 meses): 20.000 análises = R$200k receita

**Arquitetura de Agentes**
| Agente | Responsabilidade |
|--------|-----------------|
| `ContractReaderAgent` | Claude Vision + parsing estruturado de PDF/imagem de contrato |
| `ClauseAnalyzerAgent` | Classifica cada cláusula: abusiva (CDC), válida, negociável, vermelho/amarelo/verde |
| `BenchmarkAgent` | Compara cláusulas com padrão de mercado (banco de contratos por tipo) |
| `JurisprudenceAgent` | Busca decisões do TJSP/TJRJ sobre cláusulas similares nos últimos 5 anos |
| `NegotiationDrafterAgent` | Redige contra-proposta de cláusulas, e-mail de negociação, argumentação jurídica |
| `NegotiatorAgent` | Se ativado: envia e-mail, acompanha resposta, adapta proposta iterativamente |

**Integrações Técnicas**
- Claude Opus: análise jurídica de cláusulas — core do produto
- JusBrasil API ou scraping TJ: jurisprudência por tipo de contrato e estado
- Banco de cláusulas: dataset proprietário construído ao longo do tempo (moat técnico)
- WhatsApp: envio do contrato + análise resumida + link para detalhes
- E-mail: envio de contra-proposta em nome do usuário (OAuth Gmail/Outlook)

**Go-to-Market**
1. "Antes de assinar, manda aqui" — campanhas em momento de compra (busca por "contrato de aluguel", "financiamento carro")
2. Parceria com imobiliárias e corretoras: ferramenta de diferenciação para vendedores responsáveis
3. OABs de cidades menores: complemento para advogados que querem oferecer análise rápida
4. Viral: caso real de "agente encontrou cláusula que me teria custado R$15k"

**Riscos**
| Risco | Probabilidade | Mitigação |
|-------|--------------|-----------|
| Erro de análise jurídica causa dano ao usuário | Média | Disclaimer claro: "auxílio para leigos, não substitui advogado" + opção de revisar com advogado parceiro |
| Contratos muito complexos com linguagem técnica variável | Média | Fine-tuning de prompt por tipo de contrato + melhora contínua com feedback |
| OAB | Baixa | Análise de contratos por tecnologia já é mercado estabelecido (SpotDraft, Lexion, etc.) |

**KPIs 90 dias**
- 500 contratos analisados
- Conversão de análise gratuita → análise completa > 40%
- "Problema encontrado" em > 70% dos contratos (valida proposta de valor)
- Receita mês 3 > R$5.000
- CAC < R$8 (canal SEO/orgânico)

**Score Geral: 7.2/10**
MVP mais simples (6 semanas). Boa entrada de mercado. Mas ticket menor e recorrência mais baixa — melhor como módulo do Defensor que produto standalone.

---

## #9 — AGENTE PRECATÓRIO
### Caçador de Dívidas do Governo

**O Problema**
O governo brasileiro deve R$270 bilhões em precatórios — dívidas judiciais reconhecidas mas não pagas. Estima-se que 20M de brasileiros têm precatórios a receber (herdados, trabalhistas, expropriatórios) sem saber. A maioria foi originada em ações de décadas atrás, com CPFs de familiares falecidos, e os sistemas de consulta são fragmentados e inacessíveis.

**Mercado**
- TAM: R$270B em precatórios pendentes, ~20M titulares potenciais
- SAM: 3M titulares com precatório de valor identificável e reclamável
- SOM (12 meses): 5.000 consultas + 1.000 habilitações = R$600k receita

**Arquitetura de Agentes**
| Agente | Responsabilidade |
|--------|-----------------|
| `SearchAgent` | Consulta sistemas dos 27 TJs, 5 TRFs, SICONFI, CNJ Sistema de Precatórios pelo CPF |
| `ValuationAgent` | Calcula valor atualizado: SELIC + correção monetária desde data base |
| `HeirshipAgent` | Se titular falecido: mapeia cadeia sucessória, identifica herdeiros habilitáveis |
| `HabilitationAgent` | Computer-use: protocola habilitação de crédito no CNJ/TJ correspondente |
| `CessionAdvisorAgent` | Analisa propostas de cessão de crédito, compara com valor esperado de recebimento |
| `MonitorAgent` | Acompanha fila de pagamento do precatório, notifica sobre orçamentos estaduais aprovados |

**Integrações Técnicas**
- CNJ Sistema de Precatórios: API em desenvolvimento + scraping atual
- TJs (27 estados): scraping individual por portal — maior desafio técnico
- TRFs (5 regiões): portais mais padronizados (JT + JF)
- SICONFI (Tesouro Nacional): precatórios federais — API disponível
- Receita Federal: consulta CPF/CNPJ do titular
- BCB: validação de dados bancários para cessão

**Go-to-Market**
1. Isca viral: "Consulte grátis se o governo te deve dinheiro" — sem cadastro, CPF apenas
2. Tabelionatos e inventariantadores: onde precatórios herdados aparecem mais
3. Contadores: clientes PJ e PF com disputas históricas com governo
4. LinkedIn: casos de "empresa encontrou R$2M de precatório esquecido"

**Riscos**
| Risco | Probabilidade | Mitigação |
|-------|--------------|-----------|
| Dados fragmentados — TJs sem API — scraping frágil | Muito Alta | MVP com os 5 TJs de maior volume (SP, RJ, MG, RS, PR) primeiro + expansão gradual |
| Mercado de cessão de precatórios tem fraudes conhecidas | Alta | Produto apenas facilita — não intermedia cessão; conecta com cessionários regulados |
| Expectativa de prazo irreal (precatórios podem levar 15 anos) | Alta | Comunicação muito clara sobre natureza e prazo + foco em cessão como alternativa |

**KPIs 90 dias**
- 2.000 consultas realizadas (métrica de topo)
- 200 precatórios identificados com valor > R$5.000
- 50 habilitações protocoladas
- Taxa de conversão consulta→habilitação > 10%
- Receita mês 3 > R$5.000

**Score Geral: 7.0/10**
Produto diferenciado e "uau" no momento da descoberta. Fragilidade técnica de scraping dos TJs é o maior risco de execução. Melhor como produto complementar do Defensor.

---

## #10 — SCORE ARQUITETO
### Agente de Reconstrução de Crédito

**O Problema**
70 milhões de brasileiros estão negativados no Serasa ou SPC. O processo de saída da negativação é desgastante: ligar para credores, negociar, pagar, confirmar baixa, esperar atualização do bureau, monitorar score. A maioria das plataformas (Serasa Limpa Nome, Acordo Certo) facilita o pagamento mas não gerencia o processo completo de recuperação de score pós-quitação.

**Mercado**
- TAM: 70M negativados, média de R$3.500 em dívidas por pessoa = R$245B em crédito podre
- SAM: 20M com dívidas entre R$200–10.000 que podem ser negociadas digitalmente
- SOM (12 meses): 10.000 planos ativos = R$200k MRR

**Arquitetura de Agentes**
| Agente | Responsabilidade |
|--------|-----------------|
| `CreditProfileAgent` | Coleta score via Open Finance (BACEN-SCR) + simula Serasa/SPC sem query dura |
| `DebtMapperAgent` | Mapeia todas as dívidas: credor, valor original, valor atualizado, tempo de negativação |
| `NegotiationAgent` | Via APIs Serasa Limpa Nome e Acordo Certo: negocia automaticamente com cada credor |
| `PaymentAgent` | Gera boletos de negociação, integra com Pix/cartão para pagamento no app |
| `BureauMonitorAgent` | Monitora baixa nas bureaus após pagamento, notifica se não ocorrer no prazo (5 dias úteis) |
| `ScoreOptimizerAgent` | Após quitação: orienta e executa ações de score (Registrato, cartão secured, histórico positivo) |

**Integrações Técnicas**
- Serasa Limpa Nome API: parceria ou scraping de dívidas negociáveis
- Acordo Certo API: parceria para negociação automatizada
- Open Finance BACEN-SCR: histórico de crédito real (SCR = Sistema de Informações de Crédito)
- Boa Vista SCPC API: consulta e monitoramento
- Pix API: pagamento de dívidas negociadas in-app
- WhatsApp: comunicação de cada etapa + alertas de score

**Go-to-Market**
1. "Limpe seu nome em X dias" — meta concreta com plano personalizado gratuito como isca
2. SEO: "como limpar nome serasa", "negativado o que fazer", "acordo serasa" — altíssimo volume
3. YouTube: parceria com canais de educação financeira para negativados (nicho muito ativo)
4. Grupos de suporte a endividados no Facebook/WhatsApp — comunidade orgânica

**Riscos**
| Risco | Probabilidade | Mitigação |
|-------|--------------|-----------|
| Serasa e SPC limitarem acesso à API ou scraping | Alta | Múltiplas fontes: Boa Vista, SPC, Quod + negociação direta com credores via Open Finance |
| Bureaus demorarem para atualizar após pagamento | Alta | Produto monitora e escalona reclamação automática se prazo de 5 dias úteis for descumprido |
| Concorrência alta (Nubank, Serasa próprio, Acordo Certo) | Alta | Diferencial: EXECUÇÃO AUTOMÁTICA — o agente faz, não só mostra. E cobre pós-quitação (score) |

**KPIs 90 dias**
- 1.000 perfis de crédito analisados
- 200 negociações iniciadas automaticamente
- 60 dívidas quitadas (confirma viabilidade técnica)
- Score médio dos usuários: +80 pontos em 90 dias
- Receita mês 3 > R$4.000

**Score Geral: 7.5/10**
Maior TAM de todos. Concorrência mais alta. Diferencial claro existe (execução vs. consulta) mas é mais difícil de comunicar. Melhor como módulo financeiro do Defensor.

---

## Matriz de Decisão Consolidada

| # | Produto | Urgência | TAM | Ticket | MVP (sem) | Concorrência | Score |
|---|---------|----------|-----|--------|-----------|--------------|-------|
| 1 | Defensor | ★★★★★ | ★★★★★ | R$20–200 | 16 | Nenhuma | **9.2** |
| 3 | ANS Fighter | ★★★★★ | ★★★★ | R$50–200 | 10 | Muito baixa | **9.0** |
| 2 | Agente Rescisão | ★★★★★ | ★★★★ | R$30–500 | 8 | Baixa | **8.8** |
| 5 | Herança Agora | ★★★★ | ★★★ | R$2k–8k | 20 | Muito baixa | **8.5** |
| 6 | Agente INSS | ★★★★ | ★★★★★ | R$80–200 | 10 | Baixa | **8.3** |
| 4 | Open Finance Ninja | ★★★ | ★★★★ | R$10–50/mês | 12 | Média | **7.8** |
| 7 | Prontuário Vivo | ★★★ | ★★★★★ | R$20/mês | 12 | Média | **7.5** |
| 10 | Score Arquiteto | ★★★★★ | ★★★★★ | R$50–150 | 8 | Alta | **7.5** |
| 8 | Contrato Blindado | ★★★★ | ★★★ | R$10–50 | 6 | Média | **7.2** |
| 9 | Agente Precatório | ★★★ | ★★★ | R$99 + % | 8 | Muito baixa | **7.0** |

---

## Próximos Passos

Escolhida a ideia principal:
1. Criar `INITIAL.md` com: Feature, Examples, Documentation, Considerations
2. Rodar `/generate-prp` para gerar o Product Requirements Prompt completo
3. Verificar Confidence Score do PRP (deve ser 9+)
4. Rodar `/execute-prp` para iniciar implementação com validation gates
