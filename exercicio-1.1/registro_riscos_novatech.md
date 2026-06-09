# Registro de Riscos — Projeto Assistente de IA NovaTech
**Projeto:** Assistente de IA para consulta de documentação interna  
**Cliente:** NovaTech  
**Fornecedor:** DB1  
**Padrão de descrição:** PMBoK — "Devido a [CAUSA], pode ocorrer [EVENTO DE RISCO], o que resultaria em [IMPACTO]."

---

## Matriz de Probabilidade × Impacto (referência)

| Probabilidade | Faixa |
|---|---|
| Very low | < 10% |
| Low | ≥ 10% e ≤ 30% |
| Moderate | ≥ 30% e ≤ 50% |
| High | ≥ 50% e ≤ 90% |
| Very high | > 90% |

| Score | Zona |
|---|---|
| 1–4 | Verde |
| 5–9 | Amarela |
| 10–16 | Vermelha |
| 20–25 | Vermelha crítica |

---

## Risco #1 — Alucinação e respostas fabricadas com aparência de autoridade

**Descrição:**
Devido à característica intrínseca dos modelos de linguagem de gerar respostas plausíveis sem ancoragem factual obrigatória, pode ocorrer a produção de respostas incorretas com aparência de autoridade, o que resultaria em atendentes comunicando a clientes informações erradas sobre prazos, valores de frete ou regras de SLA, gerando retrabalho operacional, quebra de SLA e perda de confiança no sistema.

| Campo | Valor |
|---|---|
| Probabilidade | High (50%–90%) |
| Impacto | High (4) |
| Score | 16 — zona vermelha |
| Impacto principal | Qualidade |

**Plano de mitigação:**

**Ação 1 — Grounding obrigatório com resposta negativa explícita**
Configurar o sistema para responder exclusivamente com base nos chunks recuperados. Se o score de similaridade não atingir o threshold definido (ex.: ≥ 0,75), o assistente responde explicitamente que não localizou a informação na documentação oficial.

**Ação 2 — Exibição obrigatória da fonte com trecho âncora**
Cada resposta deve exibir documento de origem, seção e trecho exato que embasou a resposta, permitindo validação rápida pelo atendente.

**Ação 3 — Golden dataset como critério de go-live**
Construir conjunto de 80–100 perguntas com respostas esperadas. Critério de aprovação para produção: ≥ 90% de acurácia e ≤ 2% de respostas sem base documental. Responsável pela validação: designado pela NovaTech. Atividade a incluir no cronograma do projeto.

---

## Risco #2 — Documentação contraditória amplificada pelo modelo

**Descrição:**
Devido à ausência de um processo unificado de revisão entre as três áreas que mantêm a documentação (Operações, Compliance e Comercial), pode ocorrer a recuperação e apresentação de versões conflitantes de uma mesma regra ou política, o que resultaria em respostas inconsistentes ao time de atendimento, perpetuando e amplificando um problema de governança já existente sem que o sistema sinalize a contradição.

| Campo | Valor |
|---|---|
| Probabilidade | High (50%–90%) |
| Impacto | Moderate (3) |
| Score | 9 — zona amarela |
| Impacto principal | Qualidade |

**Plano de mitigação:**

**Ação 1 — Detecção e sinalização explícita de conflito na camada de retrieval**
Quando chunks recuperados para a mesma pergunta divergirem em valores, datas ou regras, o assistente sinaliza a contradição e indica as duas versões com seus respectivos documentos e datas, orientando o atendente a confirmar com a área responsável.

**Ação 2 — Auditoria direcionada nos documentos de maior uso**
Durante o discovery, identificar via entrevistas com o time de atendimento os 20% de documentos que respondem por ~80% das consultas e priorizar a resolução de contradições nesses documentos antes da indexação. Demais documentos entram com flag de "revisão pendente".

**Ação 3 — Processo de data governance como entregável do projeto**
Entregar junto ao assistente um processo documentado de atualização e revisão de documentos, definindo responsáveis por área e critério de versão vigente. Sem esse entregável, contradições se acumularão progressivamente após o go-live. Necessário alinhar se está no escopo contratado ou requer negociação adicional.

---

## Risco #3 — Expectativa da diretoria vs. o que a tecnologia entrega

**Descrição:**
Devido ao desalinhamento entre a meta estabelecida pela diretoria (redução do tempo de busca de 12 para menos de 2 minutos) e a ausência de uma definição operacional clara do que será medido, pode ocorrer uma avaliação equivocada do desempenho do sistema, o que resultaria em percepção de fracasso do projeto mesmo quando a tecnologia estiver entregando dentro do esperado, dado que parte do tempo de atendimento depende de fatores humanos e processuais fora do escopo do assistente.

| Campo | Valor |
|---|---|
| Probabilidade | Moderate (30%–50%) |
| Impacto | Very High (5) |
| Score | 15 — zona vermelha |
| Impacto principal | Qualidade percebida / Continuidade do projeto |

**Plano de mitigação:**

**Ação 1 — Definição operacional da métrica como entregável do discovery**
Formalizar com a diretoria, ainda na fase de discovery, o que será medido: tempo de consulta ao assistente (escopo da tecnologia) versus tempo total do chamado (escopo do processo). Documentar essa definição e obter aprovação formal antes do desenvolvimento.

**Ação 2 — Separação explícita entre o que depende da tecnologia e o que depende de pessoas**
Construir um fluxo documentado do atendimento mostrando onde o assistente atua e onde o tempo depende do atendente (interpretação da resposta, comunicação com o cliente, validação de casos excepcionais). Isso protege o projeto de ser responsabilizado por variáveis fora do seu controle.

**Ação 3 — Dashboard de métricas com acompanhamento desde o go-live**
Implementar medição de tempo de consulta ao assistente desde o primeiro dia de operação, com relatório periódico para a diretoria. Resultados visíveis e progressivos constroem credibilidade antes que qualquer avaliação formal ocorra.

---

## Risco #4 — Degradação silenciosa do índice (context rot)

**Descrição:**
Devido à ausência de um pipeline automatizado de sincronização entre as fontes de documentação (SharePoint, Confluence e pasta de rede) e o índice vetorial do assistente, pode ocorrer a apresentação de respostas baseadas em documentos desatualizados sem qualquer sinalização ao atendente, o que resultaria em informações defasadas sendo comunicadas a clientes de forma sistemática e silenciosa, comprometendo a confiabilidade do sistema progressivamente após o go-live.

| Campo | Valor |
|---|---|
| Probabilidade | Very High (>90%) |
| Impacto | High (4) |
| Score | 20 — zona vermelha crítica |
| Impacto principal | Qualidade |

**Plano de mitigação:**

**Ação 1 — Pipeline de sincronização automatizado por fonte**
Implementar conectores dedicados para cada fonte: SharePoint Graph API, Confluence API e monitoramento de alterações na pasta de rede. Cada conector deve detectar documentos criados, modificados ou removidos e disparar reindexação automaticamente, sem intervenção manual.

**Ação 2 — TTL (time-to-live) por tipo de documento com bloqueio automático**
Definir prazo máximo de validade do índice por categoria de documento: planilhas de frete e tabelas de SLA (reindexação em até 24h), manuais de procedimento e políticas de compliance (até 72h). Documentos que excedam o TTL sem reindexação são automaticamente removidos do índice e tratados como indisponíveis — o assistente responde que não localizou informação vigente, sem expor ao atendente um dado potencialmente defasado.

**Ação 3 — Monitoramento de freshness com alerta operacional**
Implementar alerta automático que notifique o time responsável quando documentos críticos não forem reindexados dentro do TTL definido. A resolução do problema ocorre na origem — no pipeline de sync — não no atendente ou na interface do assistente.

---

## Risco #5 — Dependência crítica da qualidade dos documentos-fonte

**Descrição:**
Devido à heterogeneidade de formatos e à ausência de padrões de estruturação nos documentos das três fontes (PDFs potencialmente escaneados, planilhas com células mescladas, documentos Word com formatação implícita), pode ocorrer a geração de chunks semanticamente incoerentes durante o processo de ingestão, o que resultaria em respostas imprecisas ou incompletas mesmo quando o documento correto for recuperado, comprometendo a qualidade do sistema independentemente da sofisticação do modelo utilizado.

| Campo | Valor |
|---|---|
| Probabilidade | High (50%–90%) |
| Impacto | High (4) |
| Score | 16 — zona vermelha |
| Impacto principal | Qualidade / Prazo |

**Plano de mitigação:**

**Ação 1 — POC do pipeline de ingestão com amostra representativa**
Executar no início do discovery uma POC do pipeline de pré-processamento com ~50 documentos de cada fonte (150 documentos no total). O objetivo é duplo: validar tecnicamente o pipeline e dimensionar os tipos e volumes de problemas de qualidade documental antes do desenvolvimento completo. Diferente de uma auditoria amostral, a POC entrega um subproduto concreto — o pipeline em estágio inicial — eliminando retrabalho.

**Ação 2 — Pipeline de pré-processamento por tipo de documento**
Implementar tratamento específico por formato: OCR para PDFs escaneados, normalização de planilhas XLSX (eliminação de células mescladas, conversão para representação tabular textual) e extração estruturada de documentos Word por seção. O pipeline cobre 100% do acervo de forma automatizada e contínua, protegendo também ingestões futuras.

**Ação 3 — Critério de qualidade mínima como portão de ingestão**
Definir critério mínimo de qualidade para inclusão no índice. Documentos que não atendam ao critério após pré-processamento são automaticamente sinalizados como indisponíveis e reportados à área responsável para adequação. Isso garante cobertura total do acervo sem depender de revisão manual ou amostragem.

---

## Risco #6 — Chunking inadequado destruindo contexto semântico

**Descrição:**
Devido à aplicação de estratégias de chunking por tamanho fixo em documentos com regras condicionais distribuídas em múltiplas seções, pode ocorrer a separação entre uma regra principal e suas condicionantes ou exceções em chunks distintos, o que resultaria em respostas tecnicamente embasadas em documentos reais mas contextualmente incompletas, levando atendentes a aplicar regras sem considerar exceções relevantes.

| Campo | Valor |
|---|---|
| Probabilidade | Moderate (30%–50%) |
| Impacto | High (4) |
| Score | 12 — zona vermelha |
| Impacto principal | Qualidade |

**Plano de mitigação:**

**Ação 1 — Adotar Azure AI Search como plataforma de indexação e retrieval**
Utilizar o Azure AI Search como solução de indexação, aproveitando os recursos nativos de chunking semântico via Document Layout skill, reranking semântico e integrated vectorization. A escolha é naturalmente alinhada ao ambiente Microsoft já existente na NovaTech (M365 E3 + Azure AI Services), eliminando a necessidade de implementação manual de estratégias de chunking.

**Ação 2 — Configuração do pipeline de ingestão com chunking semântico por seção**
Configurar o pipeline do Azure AI Search para respeitar a estrutura dos documentos — títulos, seções e parágrafos — como unidades de chunking prioritárias. Para planilhas XLSX, converter para representação tabular textual antes da ingestão, preservando a relação entre cabeçalhos e valores.

**Ação 3 — Validação de chunking no golden dataset**
Incluir no golden dataset definido no Risco #1 perguntas que envolvam regras com exceções e condicionantes. Respostas incompletas — que ignoram exceções presentes no documento — devem ser tratadas como falha no critério de aprovação para go-live, garantindo que problemas de chunking sejam detectados antes da produção.

---

## Risco #7 — Rastreabilidade comprometida pela natureza generativa do modelo

**Descrição:**
Devido à característica dos modelos de linguagem de sintetizar respostas a partir de múltiplos chunks recuperados em vez de recuperar e exibir trechos diretamente, pode ocorrer a impossibilidade de reconstituir com precisão quais fragmentos de documentos influenciaram uma resposta gerada, o que resultaria na incapacidade de auditar ou contestar uma orientação dada ao atendente, diferentemente de sistemas de busca tradicionais onde a rastreabilidade é direta e inequívoca.

| Campo | Valor |
|---|---|
| Probabilidade | Moderate (30%–50%) |
| Impacto | Moderate (3) |
| Score | 9 — zona amarela |
| Impacto principal | Conformidade / Qualidade |

**Plano de mitigação:**

**Ação 1 — Exibição dos chunks fonte como parte da resposta**
Configurar o sistema para exibir, junto a cada resposta gerada, os chunks específicos que foram recuperados e utilizados como base da síntese. Isso não elimina o problema da transformação generativa, mas cria um registro auditável do material que alimentou a resposta e permite ao atendente ou auditor confrontar a resposta com os trechos originais.

**Ação 2 — Log estruturado de cada interação com chunks recuperados**
Implementar log imutável contendo: timestamp, pergunta do atendente, chunks recuperados com identificador e versão do documento de origem, e resposta gerada. O Azure AI Search fornece nativamente os metadados dos chunks recuperados, reduzindo o esforço de implementação deste log.

**Ação 3 — Delimitação explícita do escopo de síntese no system prompt**
Instruir o modelo via system prompt a não combinar informações de chunks de documentos distintos em uma única afirmação sem sinalização explícita. Quando a resposta exigir síntese de múltiplas fontes, o modelo deve indicar cada fonte separadamente, preservando a rastreabilidade por afirmação.

---

## Risco #8 — Drift de comportamento em atualizações de modelo

**Descrição:**
Devido à possibilidade de atualizações silenciosas de versão do modelo de linguagem pelo provedor (Azure OpenAI) alterarem o comportamento de geração sem mudança alguma na codebase do projeto, pode ocorrer variação inesperada na qualidade, tom ou completude das respostas do assistente, o que resultaria em regressões imperceptíveis no comportamento do sistema em produção, comprometendo a consistência da experiência do atendente e invalidando calibragens anteriormente validadas.

| Campo | Valor |
|---|---|
| Probabilidade | Low (10%–30%) |
| Impacto | Moderate (3) |
| Score | 6 — zona amarela |
| Impacto principal | Qualidade |

**Plano de mitigação:**

**Ação 1 — Model pinning via Azure OpenAI deployment**
Fixar explicitamente a versão do modelo no deployment do Azure OpenAI, impedindo atualizações automáticas. Qualquer atualização de versão deve ser uma decisão deliberada, precedida de validação. Essa é a mitigação principal e deve ser uma decisão de arquitetura tomada antes do go-live.

**Ação 2 — Execução do golden dataset como gate de atualização de modelo**
Antes de qualquer promoção de nova versão de modelo para produção, executar o golden dataset definido no Risco #1 e comparar os resultados com a baseline aprovada. Atualizações que apresentem regressão nos critérios de acurácia são bloqueadas até investigação e revalidação.

**Ação 3 — Monitoramento contínuo de qualidade em produção**
Implementar amostragem periódica de respostas em produção para avaliação de qualidade, criando uma baseline comparável ao longo do tempo. Variações estatisticamente relevantes na qualidade das respostas disparam investigação — incluindo verificação de eventual atualização de modelo pelo provedor.

---

## Risco #9 — Sobrecarga de confiança e automação de julgamento

**Descrição:**
Devido à característica dos modelos de linguagem de produzir respostas em linguagem natural fluente, bem estruturada e com aparência de autoridade, pode ocorrer a redução progressiva do senso crítico dos atendentes em relação às respostas do assistente, o que resultaria em orientações incorretas sendo repassadas a clientes sem validação — efeito agravado pela pressão estrutural de TMA, que cria um incentivo permanente para não validar respostas, já que a validação consome tempo do chamado e prejudica o indicador do atendente.

| Campo | Valor |
|---|---|
| Probabilidade | Very High (>90%) |
| Impacto | Moderate (3) |
| Score | 15 — zona vermelha |
| Impacto principal | Qualidade |

**Plano de mitigação:**

**Ação 1 — Design de UX que preserva o julgamento humano sem penalizar o TMA**
Projetar a interface do assistente de forma que a validação seja rápida e integrada ao fluxo — não um passo adicional. Exibir o trecho âncora do documento fonte junto à resposta permite que o atendente confirme visualmente a informação em segundos, sem abrir o documento original. Validar não deve custar tempo perceptível.

**Ação 2 — Sinalização explícita de confiança por resposta**
Exibir indicador visual de confiança da resposta baseado no score de retrieval — distinguindo respostas com alta fundamentação documental de respostas com recuperação fraca. Isso direciona o esforço de validação humana para os casos onde ela é mais necessária, sem sobrecarregar o atendente em todas as interações.

**Ação 3 — Inclusão do tema no treinamento de onboarding do assistente**
Abordar explicitamente no treinamento de adoção o conceito de que o assistente é um ponto de partida, não uma fonte de verdade absoluta. Apresentar exemplos reais de casos onde a validação faz diferença, criando consciência sobre o risco sem gerar desconfiança excessiva no sistema.

---

## Risco #10 — Inconsistência de respostas por sensibilidade do modelo à formulação das perguntas

**Descrição:**
Devido à sensibilidade dos modelos de linguagem à forma como as perguntas são formuladas, pode ocorrer a geração de respostas diferentes para perguntas semanticamente equivalentes ou a resposta parcial a perguntas compostas sem sinalização de incompletude, o que resultaria em inconsistência entre atendentes que formulam a mesma dúvida de formas distintas, e em orientações incompletas para casos complexos — sem que nenhum dos dois problemas seja percebido como originado pelo sistema.

| Campo | Valor |
|---|---|
| Probabilidade | High (50%–90%) |
| Impacto | Moderate (3) |
| Score | 9 — zona amarela |
| Impacto principal | Qualidade |

**Plano de mitigação:**

**Ação 1 — Biblioteca de perguntas sugeridas por domínio**
Desenvolver na interface do assistente uma biblioteca de perguntas pré-formuladas organizadas por tema (SLA, frete, devoluções, reclamações), permitindo que o atendente selecione ou adapte perguntas já validadas em vez de formular do zero. Isso reduz a variação de vocabulário entre atendentes e aumenta a consistência das respostas.

**Ação 2 — Orientação explícita para decomposição de perguntas compostas**
Instruir o modelo via system prompt a identificar perguntas com múltiplas dimensões e respondê-las de forma estruturada, sinalizando explicitamente cada dimensão respondida e alertando quando alguma parte da pergunta não puder ser respondida com a documentação disponível.

**Ação 3 — Inclusão de variações de formulação no golden dataset**
Incluir no golden dataset definido no Risco #1 perguntas semanticamente equivalentes com formulações distintas e perguntas compostas com múltiplas variáveis. Inconsistências nas respostas a essas variações devem ser tratadas como critério de ajuste de prompt antes do go-live.

---

*Última atualização: Risco #10 aprovado — registro completo*
