# Hackathon-Serasa---AWS

# Relatório de Profiling de Dados — Hackathon

> Análise exploratória de 4 pacotes compactados sem documentação. Objetivo: entender a natureza do dado, inferir origem e municiar uma conversa direcionada com o analista de dados responsável.
> **Data da análise:** 2026-06-27. Todo o trabalho foi feito sobre cópias extraídas em `./extracted`; os `.zip` originais não foram alterados.

---

## Resumo executivo (principais achados)

- **São dados de bureau de crédito brasileiro, fortemente alinhados ao portfólio da Serasa Experian.** Nomes de produtos (Concentre, Relato, Crednet, Credit Bureau, Credit Rating), cards como "Serasa Score Empresas", "Mosaic Business", "Renda 5.0", "Score+ 5.0", "Consultas Detalhadas à Serasa" e o campo `nameTypePerson: "SERASA"` apontam para essa origem (confiança **alta**).
- **Tudo é sintético/anonimizado**, não dado de produção. Os dígitos verificadores de **CPF (5/297 válidos) e CNPJ (4/99 válidos)** são essencialmente aleatórios, e **41% dos percentuais de participação societária são > 100%** — violações de regra de negócio típicas de geração sintética.
- **Dois domínios de pessoa:** 3 pacotes são de **Pessoa Jurídica (PJ)** (Concentre, Relato, Crednet) e o Credit Bureau é de **Pessoa Física (PF)**. O pacote Rating é PJ (inclui variantes para Instituição Financeira).
- **Duas arquiteturas de JSON bem distintas:** (a) **camada de apresentação** orientada a UI (`reports → cards → sections → childrenCards/childrenTables → headers/data`) nos pacotes Concentre/Relato/Crednet/Credit Bureau; (b) **modelo de dados normalizado e tipado** (balanços, fluxo de caixa, índices, rating) no pacote Rating. O Rating é o mais rico para interpretação financeira por um LLM.
- **Há uma clara hierarquia de produtos PJ por profundidade:** Crednet = `RELATORIO_BASICO_TOP_PJ` (básico) → Concentre = `RELATORIO_INTERMEDIARIO_PJ` (intermediário) → Relato = `RELATORIO_AVANCADO_PJ_ANALITICO` (avançado).
- **O envelope contém `sessionChatId`** em todos os payloads de apresentação — forte indício de que esses JSONs já são consumidos por um assistente conversacional/LLM (relevante para o desafio do hackathon).
- **PII presente mesmo sendo sintético:** nome completo, CPF, nome da mãe, data de nascimento, sexo, endereço, telefone, e quadro societário com sócios/diretores nomeados. Mascarado neste relatório.
- **Não há arquivos compactados aninhados.** Todos os arquivos são `.json`, codificação **UTF-8 sem BOM**, válidos.

---

## 1. Descompactação

| Arquivo `.zip` original | Tamanho | Pasta de destino |
|---|---|---|
| `payload-concentre-sinteticos.zip` | 3,4 MB | `extracted/payload-concentre-sinteticos/` |
| `payloads_sinteticos_creditbureau e crednet.zip` | 2,1 MB | `extracted/payloads_sinteticos_creditbureau e crednet/` |
| `payloads_sinteticos_rating.zip` | 1,7 MB | `extracted/payloads_sinteticos_rating/` |
| `payloads_sinteticos_relato.zip` | 3,2 MB | `extracted/payloads_sinteticos_relato/` |

- Extração feita com `unzip` para subpastas separadas, sem modificar os originais.
- **Verificação recursiva:** nenhum arquivo `.zip/.tar/.gz/.rar/.7z` aninhado dentro do conteúdo extraído.

---

## 2. Estrutura do conteúdo extraído

```
extracted/
├── payload-concentre-sinteticos/
│   ├── manifest.json
│   ├── con-pj-todas-features_anonimizado.json
│   └── con-pj-todas-features_exemplo_01..30.json        (30 arquivos)
├── payloads_sinteticos_creditbureau e crednet/
│   ├── credit-bureau-todas-feature-pf(4)_sintetico_20_payloads.json
│   └── crednet-all-featuers(1)_sintetico_20_payloads.json   (41 MB)
├── payloads_sinteticos_rating/
│   ├── manifest.json
│   └── 18 arquivos *_sintetico_11_payloads.json
└── payloads_sinteticos_relato/
    ├── MANIFEST.json
    ├── Rel-PJ-todas-features_anonimizado.json
    └── Rel-PJ-todas-features_payload_01..30.json         (30 arquivos)
```

**Características gerais dos arquivos:** formato JSON, encoding UTF-8 sem BOM, sem delimitador (não são tabulares). "Linhas" não se aplicam (JSON aninhado); a granularidade real está no nível de *payload* e *report* (ver seções 3 e 4).

**Agrupamento por relação:**
- Cada pacote tem **manifest** documentando que os arquivos foram **gerados sinteticamente a partir de uma estrutura-base** (`*_todas-features.json` / `*_todas_features`). Ou seja, são *amostras* derivadas de um mesmo template por produto.
- Arquivos `_anonimizado` = 1 instância "limpa" da estrutura-base; `_exemplo_NN` / `_payload_NN` = variações sintéticas; `_sintetico_NN_payloads` = vários payloads em um único arquivo (lista ou chave `payloads`).

---

## 3. Inspeção por dataset (formato, schema, granularidade, janela temporal)

### Volumetria consolidada

| Dataset | Pasta | Arquivos de dados | Payloads | Tipo de relatório (`nameReport`/`reportName`) | Arquitetura |
|---|---|---|---|---|---|
| **Concentre** | `payload-concentre-sinteticos` | 30 (+1 anonimizado) | 30 | `RELATORIO_INTERMEDIARIO_PJ` | Apresentação (cards) |
| **Relato** | `payloads_sinteticos_relato` | 30 (+1 anonimizado) | 30 | `RELATORIO_AVANCADO_PJ_ANALITICO` | Apresentação (cards) |
| **Crednet** | `...creditbureau e crednet` | 1 (multi-payload) | 20 | `RELATORIO_BASICO_TOP_PJ` | Apresentação (cards) |
| **Credit Bureau PF** | `...creditbureau e crednet` | 1 (multi-payload) | 20 | `RELATORIO_AVANCADO_PF_NOVO_FRONT` | Apresentação (cards) |
| **Rating** | `payloads_sinteticos_rating` | 18 (multi-payload) | 198 | 6 tipos (ver abaixo) | Modelo de dados normalizado |

### 3.1 Envelope comum (Concentre / Relato / Crednet / Credit Bureau PF)

```
{ "sessionChatId": "<string, vazio nas amostras>",
  "reports": [ { typeReport, nameReport, createdDateReport, typePerson(pj|pf),
                 documentTypePerson(CNPJ/CPF), nameTypePerson, scoreModel[], cards[] } ] }
```
- **Granularidade:** 1 payload = 1 consulta/relatório de **uma entidade** (um CNPJ ou um CPF). Dentro de `reports`, há 1 report `default` (capa) + N reports `feature` (cada feature = um card).
- **Estrutura do card:** `card{ id, title, sections[ { childrenCards[ {id,title,subtitle} ], childrenTables[ {id, headers[ {headerName, reference, typeData} ], data[ {...} ] } ] } ] }`.
- **`typeData` observados** (dicionário de tipos do produto): `string, integer, currency, percent, date, boolean, cnpj, cpf, cpf/cnpj, html, icon, event`.
- **`createdDateReport`** ex.: `26/06/2026 18:22:47` → geração em jun/2026.

**Catálogo de cards por produto (features de crédito):**
- **Crednet (básico, 27 cards):** Identificação Cadastral, Participações em empresas, Limite de Crédito PJ, Pontualidade de Pagamento, Gasto Estimado, Faturamento Estimado com Recebíveis, Anotações & Consultas SPC, Histórico de pagamento comercial/financeiro (intermediário), Score de Fraude, Dívidas com Órgãos Públicos, Localização, Comportamento de Pagamento do Setor, Quadro Societário, Serasa Score Empresas, Risco de Novas Empresas, Agro Score PJ, Indicador de Longevidade/Recuperação, Score de Crédito Setorial.
- **Concentre (intermediário, 31 cards):** tudo do Crednet **+** Perfil Financeiro (ativos/passivos/resultados), Recomendação de limite, Mosaic Business, Dados Fiscais e Tributários, Anotações/Consultas SPC dos Sócios, Capacidade mensal de pagamento, Vendas com cartão.
- **Relato (avançado, 34 cards):** tudo do Concentre **+** Informações Comportamentais, Cheques Sustados, **Alerta Cadastral da Empresa e de Sócios/Administradores**, **Serasa Score – Sócios PF**, Quadro de funcionários/filiais/atividade.
- **Credit Bureau PF (21 cards):** Identificação Cadastral + complementar, Participações Societárias, **Documentos Roubados**, Consultas, Cheques Sustados, **Renda 5.0 / Renda 360 / Agro Renda Estimada**, **Score+ 5.0 / Score 360 / Agro Score PF**, Anotações & Consultas SPC, Histórico de pagamento, Recomendação de limite, Risco de Crédito do Perfil, **Alerta de Óbito**, Segmentação Mosaic, Pontualidade, Indicador de Recuperação.
- **`scoreModel`:** PF usa `HSM5`; o Rating PJ usa `C5RT` (códigos de modelo Serasa).

### 3.2 Dataset Rating (modelo de dados normalizado)

Top-level: `{ "payloads": [ { "reports": [ {...} ] } ] }`. Cada arquivo cobre 1 *tipo* de relatório × 1 *segmento* (CORPORATE, HOLDING, MIDDLE, SMALL_PLUS, SEGURADORA, CONSTRUCAO_CIVIL, INSTITUICAO_FINANCEIRA).

**6 tipos de relatório (`reportName`):**

| `reportName` | Ocorrências |
|---|---|
| `RELATORIO_CREDIT_RATING_PJ` | 66 |
| `RELATORIO_ANALISE_DE_BALANCO_PJ` | 66 |
| `RELATORIO_ANALISE_CADASTRAL_FINANCEIRA_PJ` | 33 |
| `RELATORIO_ANALISE_DE_BALANCO_CONSOLIDADO_PJ` | 11 |
| `RELATORIO_CADASTRAL_FINANCEIRO_INST_FINANCEIRA_PJ` | 11 |
| `RELATORIO_ANALISE_BALANCO_INST_FINANCEIRA` | 11 |

**Seções principais (objetos tipados):** `identificationReport`/`companyIdentification` (cadastro RF, CNAE, NIRE, natureza jurídica, nº funcionários, opção tributária), `QSAReport` (quadro societário: `partnersList`, `directorsList` com CPF/CNPJ, cargos, mandatos, % capital/voto), `companyParticipationsReport` (participações em outras empresas), `creditRating` (ver abaixo), `paymentHistory` (fornecedores, evolução de compromissos), `negativeData`, `production`, `facts`, `checkFilingsHistorical`.

**`creditRating` — núcleo financeiro (o mais valioso):**
- `riskRating`: `classRisk`, `defaultProbability`, `averageDefaultProbability`, `scoreModel` (`C5RT`).
- `balanceAnalysis[]`:
  - `balance.activeBalanceItems[]` / `passiveBalanceItems[]`: plano de contas (ex.: DISPONIVEL, APLICACOES FINANCEIRAS, FORNECEDORES, EMPREST E FINANCIAMENTOS) com **3 períodos** (`oldValue/recentValue/intermediateValue` + percentuais) e datas em `balanceDates` (earliest/intermediate/mostRecent).
  - `cashFlow.cashFlowItems[]`: EBITDA (GIR DA ATIVIDADE), geração de recursos etc.
  - `financialIndices.indexItems[]`: índices por categoria — **ESTRUTURA DE CAPITAIS, LIQUIDEZ, RESULTADOS, RELAC. COM INSTITUIÇÕES DE CRÉDITO**, com ENDIVIDAMENTO, IMOBILIZ. DO PL etc. (balanço da empresa vs. padrão do setor).
  - `deferredFixedAssetsEvolution`, `resultsStatements`.
- **Granularidade:** 1 report = 1 empresa (CNPJ) com 3 demonstrações financeiras comparadas + nota de risco. **Janela temporal:** balanços ~2023–2025; `updateDate` de cadastro 2025; datas de participação/referência até 2026.

**Amostra (mascarada) — `QSAReport.partnerCompleteReport.partnersList[]`:**
| documentType | documentId | name | status | capitalTotalValue |
|---|---|---|---|---|
| CPF | 474.***.***-83 | V*** B. R*** | ATIVA | 42.49 |
| CNPJ | 59.***.***/**14-26 | T*** P. N*** | ATIVA | 24.45 |

---

## 4. Profiling do comportamento dos dados

> Estatísticas calculadas sobre o **dataset Rating** (modelo tipado, 198 payloads) por ser o mais analisável; os demais são camada de apresentação e foram perfilados por catálogo de cards/tabelas.

**Volume.** Concentre 30 payloads × 31 cards; Relato 30 × 34; Crednet 20 × 27; Credit Bureau PF 20 × 21; Rating 198 reports em 6 tipos. Listas internas têm cardinalidade fixa por template (ex.: `directorsList` = 6, `partnersList` = 5, `activeBalanceItems` = 14, `passiveBalanceItems` = 21, `cashFlowItems` = 22, `financialIndices` = 22).

**Nulos / preenchimento.** Campos do template aparecem em ~100% dos payloads (geração sintética preenche todos os nós). Há campos string vazios intencionais (`creditRating.additionalInformation: ""`, `classRiskInsuranceSegment: ""`). Algumas listas vêm vazias por tipo (ex.: `checkFilingsHistoricalResponse: []`, `branchOffices: []`, `predecessorList: []`).

**Cardinalidade de chaves.** `documentNumber` de empresa: **121 distintos, 0 duplicados** no Rating. Em `directorsList`, `maritalStatus` e `nationality` aparecem parcialmente (22/66 e 55/66) — opcionalidade real do schema.

**Estatísticas numéricas (exemplos).** `socialCapitalValue` na ordem de 1,5–2,0 bilhões; `defaultProbability`/`averageDefaultProbability` chegam a 100,0; valores de balanço em milhares de reais (`valuesIn: MILHARES`). Percentuais de participação variam de 0% a >100% (ver qualidade).

**Faixas categóricas.** `documentType ∈ {CPF, CNPJ}`; `status ∈ {ATIVA,...}` com `statusCode`; `controlType ∈ {PRIVADO,...}`; `nature ∈ {ABERTO, FECHADO}`; `partnership ∈ {SOCIEDADE EMPRESARIA LIMITADA, SOCIEDADE ANONIMA ABERTA/FECHADA}`; `economicActivity ∈ {SERVICOS FINANCEIROS, COMERCIO ATACADISTA, TRANSPORTES, CONSTRUCAO CIVIL,...}`; `consumerGender ∈ {Masculino, Feminino}`.

**Datas.** Formatos **inconsistentes entre seções**: ISO `YYYY-MM-DD` no Rating (cadastro/balanços) vs. `DD/MM/YYYY` em alguns `updateDate` (`bankFinancialPending.updateDate: 06/12/2025`) e `DD/MM/YYYY HH:MM:SS` em `createdDateReport`. Janela: balanços 2023–2025, geração jun/2026.

**Chaves e relacionamentos (hipótese).**
- **PK de negócio:** `documentNumber`/`documentTypePerson` (CNPJ da empresa ou CPF da pessoa) identifica a entidade do payload.
- **FK/relacionamento:** `QSAReport.*.documentId` (sócios/diretores) e `companyParticipationsReport.participateds[].participatedDocumentId` ligam a entidade a **outros CNPJs/CPFs** → permite montar **grafo societário**. `participants[].documentId` referencia pessoas/empresas participantes.
- Entre datasets, **CNPJ é a chave natural** que poderia unir Crednet/Concentre/Relato/Rating do mesmo CNPJ — mas como os dados são sintéticos e gerados por template independente, **os documentos não coincidem entre pacotes** (a junção é conceitual, não factual nas amostras).

**Sinais de qualidade (importantes).**
- **Dígitos verificadores inválidos:** CPF 5/297 válidos; CNPJ 4/99 válidos → documentos são "máscaras" aleatórias, não reais.
- **Regra de negócio violada:** `participationPercentageCapitalTotal > 100%` em **122/297 (41%)** dos casos; também `participationPercentageCapital` individual > 100% (ex.: 108,02; 118,41).
- **Inconsistência semântica:** `motherName` com nome masculino para `consumerGender: Masculino` num registro de nome feminino (ISABELA) — campos gerados de forma independente.
- **`nameTypePerson: "SERASA"`** repetido em todos os payloads de apresentação → placeholder do template (o "exemplo-base" usou a própria Serasa como entidade).
- **Arquivo `_anonimizado` também é sintético** (CNPJ/endereço fake), não um registro real mascarado.
- Não foram encontradas duplicatas de entidade nem JSON quebrado; todos parseiam.

---

## 5. Origem provável (hipóteses com evidência e confiança)

| # | Hipótese | Evidências | Confiança |
|---|---|---|---|
| 1 | **Bureau de crédito Serasa Experian** (suite de produtos PJ/PF) | Nomes de produto Concentre/Relato/Crednet/Credit Bureau/Credit Rating; cards "Serasa Score Empresas", "Consultas Detalhadas à Serasa", "Mosaic Business", "Renda 5.0", "Score+ 5.0", "Score 360"; `nameTypePerson: "SERASA"`; códigos de modelo `HSM5`/`C5RT` | **Alta** |
| 2 | **Domínio de crédito/risco brasileiro** | CPF/CNPJ, NIRE, CNAE, natureza jurídica (legalNatureCode), situação na Receita Federal, SPC, Pefin/Refin/Convem, cheques sustados, protestos, valores em BRL (`REAL`/`MILHARES`) | **Alta** |
| 3 | **Saída de API que alimenta um front de relatório** (camada de apresentação) | Estrutura `cards/sections/childrenTables/headers(reference,typeData)`; `configurationLayout`, `typeChildCardElement`, ícones/eventos — vocabulário de renderização de UI | **Alta** |
| 4 | **Consumo por assistente/LLM** | Campo `sessionChatId` no envelope de todos os payloads de apresentação | **Média** |
| 5 | **Dados 100% sintéticos para testes/demo** (não produção) | Manifests dizem "sintetico"; dígitos verificadores aleatórios; %capital>100%; placeholder SERASA; arquivo "anonimizado" também fake | **Alta** |
| 6 | **Rating = produto "Relatório de Rating/Análise de Balanço" (origem distinta do front novo)** | Schema normalizado e tipado (não-card), seções contábeis completas, `riskRating` com PD e classe — perfil de API de rating corporativo | **Média-Alta** |

> O que **não** afirmo: que os 5 pacotes venham do mesmo endpoint/versão (o Rating tem arquitetura diferente); que algum CNPJ/CPF seja real (são inválidos); que exista vínculo factual de uma mesma empresa entre pacotes.

---

## 6. Dados sensíveis (PII / financeiro) identificados

Mesmo sendo sintéticos, os campos abaixo **teriam** natureza sensível em produção e devem ser tratados como PII (LGPD). Valores sempre mascarados aqui.

| Campo | Onde | Exemplo mascarado |
|---|---|---|
| CNPJ da empresa | `documentTypePerson`, `documentNumber` | `01.387.***/**46-69` |
| CPF | `document`, `documentId` (PF, sócios, diretores) | `792.***.***-52` |
| Nome completo | `fullName`, `name`, `participantName` | `I*** R. S***` |
| Nome da mãe | `motherName` (Credit Bureau PF) | `J*** R. S***` |
| Data de nascimento | `birthDate` | `2002-**-**` |
| Sexo | `consumerGender` | `Masculino` |
| Endereço | `address`, `addressLine`, `zipCode`, `district` | `TRAVESSA L***, **** - GOIANIA/GO` |
| Telefone | `phone`/`telephone` (`areaCode`,`phoneNumber`) | `(81) *****-1699` |
| Quadro societário | `partnersList`, `directorsList` (nome+doc+cargo+%) | — |
| Financeiro sensível | balanços, faturamento estimado, limite de crédito, PD/score, anotações SPC/Pefin/Refin | — |
| Documentos roubados / Alerta de óbito | cards PF | — |

---

## 7. Perguntas para o analista de dados (priorizadas)

**P0 — Bloqueadoras / origem**
1. Confirma que os dados vêm da **suite Serasa Experian** (Concentre, Relato, Crednet, Credit Bureau, Credit Rating)? Qual o sistema/endpoint e a **versão** de cada payload?
2. O pacote **Rating** vem de uma API diferente dos demais (modelo normalizado vs. camada de apresentação)? São produtos/áreas distintas?
3. Os dados são **garantidamente sintéticos** e podem ser usados livremente no hackathon, ou existe risco residual de PII real que exija tratamento LGPD?

**P1 — Semântica de campos ambíguos**
4. O que representam exatamente `oldValue/recentValue/intermediateValue` (quais datas/períodos) e por que `balanceDates` traz earliest/intermediate/mostRecent? Há sempre 3 períodos?
5. Como interpretar `riskRating.classRisk` (ex.: "21"), `defaultProbability` e `averageDefaultProbability` (escala, 0–100? PD em %?) e o `scoreModel` (`C5RT`, `HSM5`)?
6. Qual a régua dos índices em `financialIndices` (balanço da empresa **vs.** padrão do setor)? O que são `indexCategoryCode`/`indexCode`?
7. Diferença prática entre `companyParticipationsReport` (participações) e `QSAReport` (quadro societário)? `participationType` (SC/AC/SC/AD) significa o quê?
8. `typeReport: default` vs `feature`, e `typeData` (`html`, `icon`, `event`) — quais são puramente de renderização e quais carregam dado de negócio?

**P2 — Regras de negócio / qualidade**
9. Em produção, `participationPercentageCapital` é limitado a 100%? (Nas amostras 41% passam de 100% — é artefato sintético ou existe soma >100% legítima?)
10. Os **dígitos verificadores** de CPF/CNPJ são preservados em produção? (Aqui são aleatórios — impacta qualquer validação/junção.)
11. Os formatos de data deveriam ser padronizados? Hoje convivem `YYYY-MM-DD`, `DD/MM/YYYY` e `DD/MM/YYYY HH:MM:SS`.
12. Existe uma **chave única** estável por entidade que ligue um mesmo CNPJ/CPF **entre** os pacotes? Em produção os documentos coincidem entre produtos?

**P3 — Cobertura e viabilidade de produto**
13. As amostras cobrem todos os **segmentos** (Corporate, Holding, Middle, Small, Seguradora, Construção Civil, Instituição Financeira) e ambos PF/PJ que existem em produção? Falta algum produto/feature?
14. Existe **série temporal** real por entidade (vários relatórios ao longo do tempo) ou cada payload é um snapshot único? (Essencial para modelos de comportamento/tendência.)
15. Qual o **dicionário de dados oficial** (catálogo de cards, `reference`, plano de contas dos balanços, lista de modelos de score)? Há documentação dos códigos (CNAE, statusCode, legalNatureCode, participationType)?

---

## 8. Oportunidades iniciais (hipóteses, sem compromisso)

Combinando a riqueza do **Rating** (financeiro estruturado) com a amplitude dos **relatórios de apresentação** e o gancho do `sessionChatId` (consumo por LLM):

- **Copiloto de análise de crédito (LLM):** resumir automaticamente balanço + índices + QSA + rating em um parecer textual, respondendo perguntas em linguagem natural sobre uma empresa. O `sessionChatId` sugere que o produto já caminha nessa direção.
- **Recomendador de tier/produto:** dado o perfil da empresa, sugerir o nível adequado (Básico→Intermediário→Avançado) e quais features acionar — *upsell* guiado por dado.
- **Alerta de risco proativo:** monitorar `riskRating`/PD, anotações SPC, alertas cadastrais e cheques sustados para disparar early-warning de inadimplência.
- **Score explicável:** usar o LLM para traduzir índices financeiros (liquidez, endividamento, estrutura de capitais) em explicações acionáveis ("por que o score caiu").
- **Inteligência de rede societária:** a partir de `participateds`/`QSA`, mapear grupos econômicos e risco de contágio entre empresas ligadas (grafo de sócios).
- **Renda/limite para PF + Agro:** features `Renda 5.0/360`, `Agro Renda/Score` habilitam produtos de crédito segmentados (rural, consignado, limite recomendado).

> Próximo passo sugerido: validar as perguntas P0/P1 com o analista para então prototipar **um** desses caminhos (o copiloto de crédito sobre o dataset Rating é o de maior densidade de dado e menor dependência de UI).

---

### Apêndice — Método e ressalvas
- Profiling executado com scripts Python próprios (`profiler.py`, `catalog.py`) que achatam os caminhos do JSON, inferem tipos e coletam amostras; catálogo de cards/tabelas para os pacotes de apresentação.
- O arquivo `crednet (41 MB)` foi processado integralmente em memória; demais arquivos idem. Onde cito estatísticas do Rating, são sobre os 198 payloads dos 18 arquivos.
- Todos os valores de PII neste relatório foram **mascarados**; nenhum documento/identificador real é exposto (e, de qualquer modo, são sintéticos).
