# PRD — PulseAI: do dado cru ao insight preditivo no relatório Serasa
### Iniciativa **PulseAI** — camada de inteligência que evolui o chat do **Polaris** para um analista conversacional de relatórios

> **Convenção de nomes.** **Polaris** = o produto/assistente que já existe hoje (o relatório com o chat de IA que lê o JSON e explica o conteúdo ao cliente). **PulseAI** = o codinome desta iniciativa de evolução: a **camada de inteligência** adicionada sobre o chat do Polaris, descrita neste documento.


## 1. Resumo executivo

A Serasa já entrega relatórios (hoje, 5 tipos) com um assistente de IA acoplado que **explica o conteúdo do JSON do relatório**. O problema é duplo: o assistente devolve **dado cru** (um número sem contexto) e cada relatório é uma **foto estática** — não mostra como o comportamento da entidade mudou ao longo do tempo. O cliente, então, fica com a parte mais cara da tarefa: interpretar o número, compará-lo no tempo e decidir o que fazer.

A iniciativa **PulseAI** evolui o chat do **Polaris** de um *assistente de consulta* para um **analista conversacional de relatórios**: ele contextualiza o dado, explica o score, mapeia a rede societária, **detecta e narra variações de comportamento entre consultas** e oferece **análise preditiva** sobre o que tende a acontecer. Tudo isso governado por **Guard Rails** que restringem o assistente a responder **apenas sobre a entidade e as features que o cliente contratou** — protegendo o capital de dados da empresa — e por uma **camada de memória** que persiste cada consulta para enriquecer a base ao longo do tempo.


## 2. Problema

**Como funciona hoje.** O cliente recebe um dos 5 tipos de relatório e conversa com um chat que **explica a informação com base no JSON** daquele relatório. A explicação é repassada ao **analista do cliente**, que faz a interpretação final.

Duas dores se somam:

1. **Dado cru, não acionável.** O cliente pergunta "qual a receita da empresa?" e recebe "R$ 379 bilhões" — um número solto, sem contexto, sem comparação e sem próximo passo. Gerar o dado não é o problema (os times de score e os blocos do relatório já o produzem); o problema é a **forma como o dado chega**: cru demais para virar decisão.
2. **Foto estática, sem histórico.** Cada relatório é um **snapshot** (uma "foto" com data de geração). Ele **não expressa variação no tempo**: se a entidade mudou de comportamento — score caiu, surgiu uma restrição, a composição societária mudou — **quem consulta não consegue ver essa mudança**. Essa cegueira temporal é uma dor direta do lado do cliente.

**Consequência.** O cliente carrega sozinho a tarefa mais cara — interpretar o número, reconstruir mentalmente o histórico e decidir. Isso alonga o ciclo de análise e reduz o valor percebido do relatório.

**Oportunidade.** Adicionar uma **camada de inteligência** ao chat explicativo que (a) tire a complexidade de interpretação do lado do cliente, (b) torne visível a **evolução de comportamento** e (c) ofereça **leitura preditiva** — encurtando a análise e gerando valor real.


## 3. Solução

Evoluir o chat do **Polaris** com a camada **PulseAI**, sobre os dados que a Serasa já possui, transformando o *assistente de consulta* em **analista conversacional**. A entrega se organiza em **cinco pilares de valor** e **dois mecanismos transversais**.

**Pilares de valor**

1. **Da informação ao insight.** Contextualizar cada dado do relatório (de onde vem, o que significa, como se compara) em vez de devolvê-lo cru, sempre apontando um próximo passo.
2. **Memória e evolução temporal.** Tornar visível a **variação de comportamento** entre consultas: comparar a foto atual com fotos anteriores da mesma entidade e narrar o que mudou (score, restritivos, faturamento, quadro societário).
3. **Análise preditiva.** Estimar **para onde o comportamento tende a ir** — trajetória de score, probabilidade de deterioração/evento negativo e propagação de risco na rede — com saída estatística traduzida em linguagem acionável.
4. **Score explicável.** Explicar por que o score está no patamar atual, quais fatores pesaram mais e quais ações tendem a melhorá-lo.
5. **Inteligência da rede societária.** Mapear o **quadro de sócios** e empresas relacionadas, mostrando vínculos, risco compartilhado, concentração de sócios e propagação de impacto financeiro.

**Mecanismos transversais**

- **Guard Rails (governança de escopo).** O assistente só consulta e responde sobre **a entidade pesquisada** e **as features que o cliente contratou** (ver §7). Pesquisou Petrobras → só histórico/insight de Petrobras; contratou comportamento de crédito → não navega para além disso.
- **Enriquecimento e retroalimentação.** Cada consulta é persistida e usada para **enriquecer a base de conhecimento** ao longo do tempo, alimentando os pilares 2 e 3 (ver §8).


## 4. Proposta de valor

**Headline.** Transformar dado em decisão: o cliente deixa de receber números soltos e fotos isoladas e passa a receber **interpretação acionável, evolução no tempo e leitura preditiva**, com a rastreabilidade que a confiança no dado exige — e estritamente dentro do que contratou.

**Por persona**
- **Analista de crédito:** decide mais rápido e com justificativa rastreável; vê a tendência, não só o ponto.
- **Dono/gestor de PME:** entende sua situação sem precisar de um especialista para traduzir os números.
- **Gestor de risco:** enxerga o risco que o número isolado esconde — variação no tempo, vínculos societários, concentração e propagação.


## 5. Contexto e escopo

**Não é greenfield.** A Serasa já opera (a) times que produzem os **scores** e (b) o **Polaris** — assistente de IA acoplado ao relatório que hoje responde com dados crus a partir do JSON. Este PRD descreve a **evolução desse assistente** (via camada PulseAI), reaproveitando as fontes de dados internas existentes.

**Fonte de dados = dados internos da Serasa.** O assistente lê os dados que a Serasa já possui — blocos do relatório (cadastrais, financeiros, restritivos), o score e seus fatores, e os dados de sócios/empresas relacionadas. **Não** há upload de arquivos pelo cliente como mecanismo central. O insumo é o **payload JSON do relatório contratado**.

**Escopo contratado é fronteira.** O conjunto de *features* presente no payload representa **o que aquele cliente comprou**. Esse conjunto define o limite do que o assistente pode consultar e responder (ver §7).


## 6. Personas

- **Analista de crédito (instituição financeira / fornecedor).** Consulta o relatório de uma empresa ou pessoa para decidir concessão, limite e condições. Quer interpretar receita, score e vínculos rapidamente e justificar a decisão.
- **Dono / gestor de PME.** Consulta o próprio relatório (ou de clientes/fornecedores) sem ser especialista em crédito. Quer entender "o que esse número significa para mim e o que eu faço agora".
- **Gestor de risco.** Olha carteira e contraparte; preocupa-se com risco compartilhado, concentração de sócios e propagação de problemas entre empresas ligadas.

*[SUPOSIÇÃO: personas derivadas do briefing; validar com Produto qual(is) é(são) o foco do MVP, pois muda a linguagem dos insights.]*


## 7. Guard Rails — governança de escopo (requisito central)

**Princípio.** A camada **PulseAI** opera como um **RAG de domínio fechado** sobre exatamente o conteúdo do **payload contratado** do Polaris — nada além. Isso protege o capital de dados da empresa: o cliente não pode, via conversa, extrair informação que não comprou.

**Duas dimensões de escopo**

1. **Trava por entidade (entity-locked).** A conversa fica restrita à entidade do relatório consultado. *Pesquisou Petrobras → o assistente só entrega dados/histórico/insight de Petrobras.* A única extensão permitida são as entidades que **já fazem parte do payload contratado** (ex.: sócios listados no quadro societário daquele relatório).
2. **Trava por feature (feature-locked).** O assistente só responde sobre as **features/cards efetivamente presentes no payload** (= contratadas). Se o cliente contratou "comportamento de crédito", não pode usar o chat para navegar em features que não comprou.

**Regras de implementação**
- **Filtro determinístico antes do retrieval.** Toda recuperação de contexto é pré-filtrada por `entidade` + `feature contratada` (metadados do payload). O modelo nunca "vê" o que está fora do escopo.
- **Sem busca externa.** O assistente não inventa nem busca dados fora do payload. Ausência de dado → resposta explícita de indisponibilidade, não preenchimento por suposição.
- **Rastreabilidade obrigatória.** Cada afirmação relevante deve ser ancorada a um `id`/`card` do payload (ver §9). Insight sem lastro não é emitido.
- **Recusa graciosa fora de escopo.** Pergunta fora da entidade/feature contratada → o assistente recusa com clareza e, quando fizer sentido, sinaliza a feature que precisaria ser contratada (gancho comercial), sem revelar o conteúdo.

**Critério de aceite.** Suite de testes adversariais (perguntas que tentam extrair entidade/feature não contratada) com **zero vazamento**.


## 8. Camada de memória, histórico e enriquecimento

A análise temporal e a preditiva (pilares 2 e 3) dependem de **histórico** — que **não existe nativamente no dado-fonte** (ver §9). Logo, a solução precisa **construir** esse histórico.

- **Persistência por consulta.** Cada consulta vira um **registro datado** (snapshot da entidade + features consultadas + valores dos `id`s). "Consultou Petrobras hoje" → armazena a foto de hoje.
- **Retroalimentação da base.** O acúmulo de snapshots por entidade forma a **série temporal** que alimenta a narrativa de variação e o modelo preditivo. A base de conhecimento melhora a cada consulta.
- **Recuperação da última interação.** Ao reabrir/consultar a mesma entidade, o assistente recupera a(s) interação(ões) anteriores para comparar e contextualizar.
- **Sempre dentro do escopo.** O enriquecimento respeita os Guard Rails: só se acumula histórico das **features que o cliente consultou/contratou**. Inclui, quando contratado, a evolução do **quadro de sócios**.
- **Cold start.** Na primeira consulta de uma entidade não há histórico próprio; o valor temporal/preditivo cresce conforme as consultas se acumulam (ver §10.4 para como a POC contorna isso e ainda assim entrega um modelo preditivo).


## 9. Realidade dos dados (insumo técnico)

Estrutura observada nos payloads sintéticos disponíveis:

- **Hierarquia.** `reports[] → cards[] → sections[] → campos com `id`/`value``. Os `id`s são os **pontos de dado granulares** que o assistente referencia (lastro de rastreabilidade).
- **Uma entidade por payload.** Cada arquivo concentra **uma entidade**. No PJ, um relatório `default` + ~31 relatórios `feature` da **mesma empresa** (cada feature = um produto contratado). No PF, múltiplos `reports` da **mesma pessoa**.
- **`typeReport` = `default` | `feature`.** O conjunto de `feature` presentes **é o contrato** — base direta para o feature-locking dos Guard Rails (§7).
- **Foto, não filme.** Há `createdDateReport` (data da foto), mas **não há série temporal nativa**: arquivos/payloads distintos correspondem a **entidades diferentes**, não à mesma entidade ao longo do tempo. *Isso confirma a dor do §2.2 e fundamenta a necessidade da camada de memória (§8).*
- **Rede societária rica.** No PJ há cards como "Quadro Societário Mais Completo", "Informações sobre Sócios e Administradores", "Sócios e acionistas", score de sócios e anotações SPC de sócios — insumo do pilar 5.

**Implicação para o preditivo.** Como não há histórico nativo, a POC precisa **construir a dimensão temporal** (persistência real + série sintética/seed) para treinar e validar um modelo estatístico (ver §10.4).


## 10. Plano de desenvolvimento da POC (PulseAI)

### 10.1 Objetivo da POC
Demonstrar, ponta a ponta e sobre dados sintéticos, que o **Polaris** com a camada **PulseAI** consegue: **(1)** transformar dado cru em insight rastreável; **(2)** respeitar Guard Rails com zero vazamento; **(3)** persistir consultas e narrar variação de comportamento; **(4)** entregar um **componente preditivo estatístico funcional**; e **(5)** ler a rede societária. Alvo: **1 caso PJ e 1 caso PF** completos.

### 10.2 Dados de teste (recomendados)
- **PJ (máximo de features).** `data/payloads_sinteticos_relato/Rel-PJ-todas-features_payload_01.json` — relatório `RELATORIO_AVANCADO_PJ_ANALITICO`, CNPJ **27.287.628/3341-58** (nome sintético **SERASA**). É o mais rico: **317 `id`s / 34 cards / ~70 child-cards**. *(317 ids e 34 cards confirmados na inspeção.)*
- **PF (máximo de features).** `data/payloads_sinteticos_creditbureau e crednet/credit-bureau-todas-feature-pf(4)_sintetico_20_payloads.json` — **payload #0**, relatório `RELATORIO_AVANCADO_PF_NOVO_FRONT`, CPF **865.978.992-02** (**TIAGO DIAS LIMA**). Único conjunto PF disponível, já com todas as features: **173 `id`s / 21 cards**. *(confirmado na inspeção.)*
- **Coorte de apoio.** Os demais payloads (31 PJ / 20 PF) são **entidades distintas** — úteis como **amostra transversal** para treinar modelos de risco e como base para gerar séries sintéticas (§10.4).

### 10.3 Arquitetura proposta
1. **Ingestão & normalização.** Parser do payload → "fatos" estruturados `(entidade, feature, card, id, valor, data)` + **inventário de features** (= mapa do contrato).
2. **Indexação.** Fatos indexados (estrutural + vetorial) com **metadados de entidade/feature** para filtragem de escopo.
3. **Camada de Guard Rail.** Filtro determinístico `entidade + feature` antes do retrieval; política de recusa e de rastreabilidade (§7).
4. **Camada de memória.** Store de snapshots por entidade/data; *diffing* entre consultas; recuperação da última interação (§8).
5. **Camada preditiva.** Modelos estatísticos servidos como serviço de inferência (§10.4).
6. **Camada de insight (LLM).** Orquestra retrieval + histórico + saída preditiva e gera a **narrativa acionável citando `id`s**.
7. **Chat.** Interface conversacional que costura tudo, mantendo `sessionChatId`.

### 10.4 Componente preditivo (detalhado)
**Desafio de dados.** Sem série temporal nativa. Estratégia em três frentes:
- **(A) Modelos transversais (cohort).** Usar os 31 PJ / 20 PF como amostras independentes para treinar classificadores de risco (ex.: probabilidade de existir/registrar anotação negativa; faixa de score) a partir das features dos `id`s/cards. Não exige tempo.
- **(B) Série temporal sintética/seed.** Gerar **trajetórias longitudinais por entidade** (envelhecendo as features ao longo de N períodos com processos estocásticos plausíveis) para treinar e **backtestar** previsão de **trajetória de score** e **early-warning** de deterioração. Permite demonstrar o preditivo já na POC.
- **(C) Persistência real.** A partir do go-live da POC, cada consulta vira um ponto **real** da série — migrando gradualmente de sintético para real.

**Alvos (targets).** (i) trajetória/faixa de score no próximo período; (ii) probabilidade de deterioração (surgimento de restritivo ou queda de faixa); (iii) propagação de risco na rede societária (risco do sócio → risco da empresa).

**Modelagem.** Transversal: gradient boosting (XGBoost/LightGBM) ou regressão logística. Temporal: modelo de trajetória sobre features defasadas (tendência/drift; opcionalmente ARIMA/Prophet-like conforme o volume permitir). A **camada LLM traduz** a saída do modelo em linguagem acionável, sempre citando os `id`s que sustentam a leitura.

**Validação.** Holdout transversal (AUC/F1 para deterioração; MAE/acerto de faixa para trajetória); backtesting na série sintética; avaliação humana da qualidade do insight; e a suite de Guard Rail (predições só sobre entidade/feature contratada).

**Ressalva honesta.** A validade estatística na POC é **limitada pelo dado sintético**; produção robusta exige histórico real acumulado (frente C). A POC entrega, ainda assim, um **pipeline preditivo funcional, validável e demonstrável**.

### 10.5 Fases e marcos (indicativo)
- **Fase 0 — Ingestão (Sem. 1).** Parser + normalização + inventário de features (mapa de contrato). *Entregável:* fatos estruturados para SERASA (PJ) e TIAGO (PF).
- **Fase 1 — Insight + Guard Rails (Sem. 2).** Chat de insight (contextualização, score explicável, rede societária) com Guard Rails determinísticos e rastreabilidade. *Entregável:* PJ e PF respondendo com lastro e zero vazamento.
- **Fase 2 — Memória & variação (Sem. 3).** Persistência de consultas + diff + narrativa de variação entre fotos. *Entregável:* "o que mudou desde a última consulta".
- **Fase 3 — Preditivo (Sem. 4–5).** Frentes A/B do §10.4 + integração da narrativa preditiva no chat. *Entregável:* previsão de trajetória/deterioração demonstrável.
- **Fase 4 — Avaliação & demo (Sem. 6).** Suite de Guard Rail, métricas preditivas, eval humano; demo PJ e PF ponta a ponta.

### 10.6 Critérios de sucesso (métricas)
- **Guard Rail:** 100% das respostas dentro do escopo contratado (0 vazamento) na suite adversarial.
- **Rastreabilidade:** ≥95% das afirmações ancoradas a um `id`/`card`.
- **Preditivo:** metas por tarefa no backtest (ex.: AUC ≥ 0,75 para deterioração; acerto de faixa de score em backtest).
- **Valor para o cliente (proxy):** redução do nº de perguntas até a decisão / tempo de análise.
- **Qualidade do insight:** avaliação humana (escala) sobre amostra de respostas.

### 10.7 Riscos e mitigações
- **Sem histórico nativo → cold start.** Mitigação: camada de persistência (C) + série sintética/seed (B) para demonstrar valor já na POC.
- **Alucinação fora do escopo.** Mitigação: Guard Rail determinístico + citação obrigatória de `id` + recusa graciosa.
- **Volume do payload (~2 MB).** Mitigação: chunking por card/feature e recuperação seletiva.
- **Validade estatística do sintético.** Mitigação: comunicar como limitação de POC; planejar coleta real (frente C) para o piloto.
- **PII/LGPD.** Mitigação: POC roda exclusivamente sobre dados **sintéticos**.


## 11. Fora de escopo (POC)
- Upload de arquivos pelo cliente como fonte primária.
- Integração com os pipelines de produção dos times de score.
- Modelo preditivo com validade estatística de produção (depende de histórico real acumulado).
- Atendimento a mais de 1 caso PJ + 1 caso PF na demo (a coorte é insumo de treino, não alvo de demo).


## 12. Suposições e questões em aberto
- *[CONFIRMADO]* **Polaris** é o produto existente (relatório + chat de IA que lê o JSON); **PulseAI** é a iniciativa/camada de inteligência adicionada sobre ele.
- *[SUPOSIÇÃO]* O conjunto de `feature` presente no payload equivale ao que o cliente contratou (base do feature-locking). **Validar com Produto** a relação payload ↔ contrato.
- *[ABERTO]* Foco de persona do MVP (muda a linguagem dos insights).
- *[ABERTO]* Definição precisa dos targets preditivos prioritários (trajetória de score x deterioração x propagação na rede).
- *[ABERTO]* Política de retenção/privacidade dos snapshots persistidos na camada de memória (frente C) para produção.
- *[ABERTO]* Origem do valor numérico do score (o `scoreModel` traz o modelo, ex.: PF = `HSM5`; o valor vive nos cards) — confirmar card/`id` canônico do score.
