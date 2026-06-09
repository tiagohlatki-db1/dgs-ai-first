# Avaliação de Riscos — Assistente IA NovaTech
**Projeto:** Assistente de Atendimento Interno — NovaTech  
**Elaborado por:** Tiago Hlatki (Delivery Manager)  
**Data:** Junho/2026  
**Destinatários:** Diretoria NovaTech, Tech Lead, Time interno DB1

---

## Contexto

A NovaTech opera um volume de aproximadamente 320 chamados/dia de atendimento interno. O projeto propõe substituir parcialmente esse atendimento por um assistente de IA generativa alimentado por ~1.250 fontes de documentação (800 documentos em SharePoint, 400 páginas no Confluence e 50 planilhas em pasta de rede). O prazo estimado é de 3 meses e a infraestrutura-base é Azure.

Este documento identifica os riscos técnicos derivados das características intrínsecas de modelos de linguagem (LLMs) e da arquitetura RAG (*Retrieval-Augmented Generation*), com foco em impactos de prazo, custo e qualidade.

---

## Riscos Técnicos — IA Generativa

### R1 — Conflito silencioso entre versões de documentos
**Descrição:** O SharePoint contém documentos em atualização mensal sem garantia de descarte das versões anteriores. Quando o pipeline de ingestão indexar, por exemplo, `PROC-042` e `PROC-042-v2` simultaneamente, o modelo pode recuperar ambos e sintetizar uma resposta que mistura regras de versões diferentes — como aplicar multiplicadores de um tier revogado junto a procedimentos da versão vigente — sem nenhum sinal de alerta para o atendente.

| Campo | Avaliação |
|-------|-----------|
| **Probabilidade** | Alta — documentos sem versionamento explícito são a regra, não exceção |
| **Impacto** | Qualidade crítico: respostas tecnicamente plausíveis mas incorretas, de difícil detecção sem auditoria |
| **Prazo/Custo** | Médio: retrabalho no pipeline após detecção em homologação ou produção |

**Mitigação:** Implementar no pipeline de ingestão um campo obrigatório `data_vigencia` e `versao` para todos os documentos do SharePoint. Configurar o prompt do sistema para instruir o modelo a priorizar explicitamente o documento com `data_vigencia` mais recente quando houver conflito. Responsável: Tech Lead (pipeline) + Operações/NovaTech (metadados).

---

### R2 — Alucinação em lacunas de procedimento
**Descrição:** LLMs preenchem lacunas de informação com conteúdo estatisticamente plausível. Se um atendente perguntar sobre um procedimento que existe parcialmente na documentação (ex.: escalada de chamados de tier 3 não documentada formalmente), o modelo pode fabricar etapas coerentes com o contexto geral mas inexistentes na política real. O risco é amplificado pelo fato de que o atendente, ao receber uma resposta fluente e estruturada, tende a confiar sem verificar.

| Campo | Avaliação |
|-------|-----------|
| **Probabilidade** | Média — correlata à completude da documentação; com ~1.250 fontes e cobertura parcial de processos, há brechas |
| **Impacto** | Qualidade alto: procedimentos inventados podem gerar erros operacionais, penalidades contratuais ou retrabalho |
| **Prazo/Custo** | Alto: detecção tardia implica escopo adicional de curadoria e retreinamento do pipeline |

**Mitigação:** Definir no contrato de resposta do assistente que toda resposta deve incluir a citação do trecho-fonte (chunk + nome do documento). Implementar um gate de "cobertura mínima": se o retriever não localizar chunk com score de similaridade acima de limiar definido (ex.: 0.75), o assistente responde "Não encontrei documentação específica para esse caso — acione o especialista" em vez de especular. Responsável: Tech Lead (prompt engineering + threshold de RAG).

---

### R3 — Degradação por volume de contexto (*context rot*)
**Descrição:** Modelos de linguagem não processam janelas de contexto de forma uniforme — há evidência consolidada de que a atenção decai para conteúdos posicionados no meio de contextos longos (o fenômeno "lost in the middle"). Com ~1.250 fontes e consultas que podem recuperar múltiplos chunks do SharePoint, Confluence e planilhas simultaneamente, o contexto enviado ao modelo pode ultrapassar 30–40K tokens por requisição. Chunks relevantes posicionados no centro do prompt serão sub-ponderados, degradando a qualidade das respostas sem erro explícito.

| Campo | Avaliação |
|-------|-----------|
| **Probabilidade** | Alta — o volume de documentação (~1.250 fontes) combinado com documentos sem estrutura clara (planilhas XLSX, wikis extensas) favorece retrieval de chunks excessivos |
| **Impacto** | Qualidade alto + Custo médio: respostas inconsistentes por degradação silenciosa; custo de tokens elevado por contexto inflado |
| **Prazo** | Médio: só detectável em testes de carga e qualidade, que podem não estar previstos no escopo original de 3 meses |

**Mitigação:** Limitar o número de chunks recuperados por requisição (ex.: top-5 com reranking) e definir tamanho máximo de chunk durante a ingestão (ex.: 512 tokens com sobreposição de 64). Realizar testes de regressão de qualidade com perguntas-âncora ao longo do desenvolvimento, não apenas ao final. Responsável: Tech Lead. Custo de tokens deve ser estimado no orçamento com margem de 30%.

---

### R4 — Estrutura inadequada das planilhas para RAG
**Descrição:** As 50 planilhas XLSX da pasta de rede (Comercial) contêm provavelmente tabelas de preços, tiers e multiplicadores — dados críticos para o atendimento. Planilhas são estruturas bidimensionais: o sentido de uma célula depende do cruzamento de linha e coluna. Pipelines de ingestão que convertem XLSX para texto plano perdem essa relação (ex.: "Tier 2 | Multiplicador 1.35 | SLA 4h" vira "Tier 2 Multiplicador 1.35 SLA 4h" sem o contexto da tabela). O modelo pode interpretar valores fora de contexto e responder com multiplicadores errados para o tier do cliente.

| Campo | Avaliação |
|-------|-----------|
| **Probabilidade** | Alta — parsers genéricos de XLSX raramente preservam semântica tabular |
| **Impacto** | Qualidade crítico: erros em valores financeiros e de SLA têm impacto contratual direto |
| **Prazo/Custo** | Alto: tratamento especializado de planilhas é esforço não trivial, raramente estimado no escopo inicial |

**Mitigação:** Exigir do Tech Lead uma estratégia específica para ingestão de XLSX antes da aprovação do cronograma — não aceitar "parser genérico". Alternativas incluem: conversão para markdown tabular com cabeçalhos preservados, ou extração via código estruturado (Python + openpyxl) com serialização JSON por linha. Validar com casos de teste que cruzem tier × multiplicador × SLA. Responsável: Tech Lead + Comercial/NovaTech (para confirmar estrutura das planilhas).

---

### R5 — Gap entre expectativa da diretoria e capacidade real do modelo
**Descrição:** Diretoria tende a projetar desempenho de IA a partir de demos curados, que selecionam casos simples e documentação bem estruturada. Em produção, com documentação contraditória, perguntas ambíguas e casos-borda não documentados, a taxa de respostas corretas e úteis tende a ser significativamente menor. Se o projeto for entregue sem definição prévia de métricas de sucesso, a diretoria avaliará o resultado por percepção subjetiva — o que frequentemente leva a insatisfação mesmo com entrega tecnicamente adequada.

| Campo | Avaliação |
|-------|-----------|
| **Probabilidade** | Alta — ausência de métricas pré-definidas é padrão em projetos de IA corporativa |
| **Impacto** | Custo alto: escopo aberto gera ciclos infinitos de ajuste; risco reputacional para DB1 |
| **Prazo** | Alto: sem critério de aceitação, não há definição de "done" |

**Mitigação:** Fixar no kickoff, com assinatura da diretoria NovaTech, um documento de critérios de aceitação mensuráveis: ex. "≥80% das respostas avaliadas por amostragem semanal devem ser classificadas como corretas por um especialista de Operações", "100% das respostas devem citar fonte". Responsável: Delivery Manager (DB1) deve conduzir esse alinhamento antes da assinatura do contrato de execução.

---

## Perguntas para o Tech Lead — Antes de Confirmar o Cronograma

**P1 — Como será feita a ingestão das planilhas XLSX e qual é a estratégia para preservar o relacionamento entre linha, coluna e cabeçalho?**  
*Motivação:* O risco R4 mostra que parsers genéricos destroem a semântica tabular. A resposta revelará se o Tech Lead já dimensionou esse esforço ou se está subestimando o tratamento de dados estruturados no pipeline.

**P2 — Qual é a estratégia de detecção e resolução de documentos duplicados ou versionados no pipeline de ingestão, considerando que SharePoint e Confluence são atualizados de forma independente e com frequências diferentes?**  
*Motivação:* O risco R1 depende inteiramente do pipeline de dados, não do modelo. Se a resposta for "vamos indexar tudo e o modelo vai saber escolher", o cronograma de 3 meses está subavaliado.

**P3 — Como será implementado o mecanismo de fallback quando o retriever não encontrar documentação com confiança suficiente — e esse limiar de confiança já está definido com base em testes ou é uma estimativa inicial?**  
*Motivação:* O risco R2 (alucinação) é mitigado principalmente pelo controle do retriever, não pelo ajuste de prompt. Um Tech Lead que não tem resposta para essa pergunta ainda não dimensionou o componente mais crítico da arquitetura RAG.

---

## Nota sobre o Processo de Elaboração

Este documento foi produzido com apoio iterativo do Claude (Anthropic). A primeira versão identificou riscos genéricos (ex.: "a IA pode errar"). Em rodadas de refinamento, foram incorporados: (1) especificidade ao domínio NovaTech com exemplos de documentos e estruturas de dados reais; (2) o risco de context rot com fundamentação técnica ("lost in the middle"); (3) o risco de ingestão de XLSX como item independente, separado de alucinação genérica; e (4) reformulação das perguntas ao Tech Lead para focar em pipeline de dados, não em escolha de modelo. O histórico completo desta conversa com o Claude constitui a evidência de iteração solicitada no enunciado.
