# Relatório de Arquitetura — PulseAI (diagnóstico por camada)

POC: camada de inteligência sobre o chat do Polaris. **34 módulos Python**, organizados em 8 camadas. Por padrão roda **100% determinístico** (sem LLM); o caminho Bedrock/Anthropic existe e é opcional (`PULSEAI_USE_LLM=1`).

---

## Fluxo de um pedido (de ponta a ponta)

```
Navegador (Chainlit)
   └─ app/main.py            recebe a mensagem, escolhe o motor, NUNCA envia interno ao browser
        └─ app/session.py    liga a sessão -> entidade + ScopeLock + FactStore
   ┌──────────────── escolhe o motor (config.offline_mode) ────────────────┐
   ▼ OFFLINE (padrão)                                    ▼ ONLINE (opcional)
   llm/local_analyst.py                                  llm/orchestrator.py
   (roteia por palavra-chave)                            (loop de tool use + Bedrock)
        └──────────────► llm/tools.py (dispatch) ◄──────────────┘
                              │  valida ESCOPO server-side
            ┌─────────────────┼──────────────────────────┐
            ▼                  ▼                          ▼
     scope/guardrails    retrieval/facts_repo      memory/ + predictive/
     (trava entidade)    (Facts por card_id)       (variação + previsão)
            └──────────────► llm/presenter.py (allowlist: só texto de negócio)
                                  └► security/sanitize.scrub (rede final)
                                        └► volta ao navegador (texto limpo)
```

---

## Camada 1 — Configuração e entrada

| Arquivo | Linhas | O que faz | Onde olhar se quebrar |
|---|---|---|---|
| `config.py` | 178 | Paths dos payloads, modelo, flags. **`USE_LLM` (default off)** e `offline_mode()` decidem o motor. Lê `.env`, credenciais Bedrock e CA/TLS. | `python -m pulseai.config` imprime o diagnóstico (USE_LLM, provedor, modo offline) **sem expor segredos**. |
| `app/main.py` | 337 | Entrypoint Chainlit: `on_chat_start`, `on_message`, botão **Limpar conversa**, replay do transcript. Escolhe motor; se o online falhar, **cai no determinístico**. Só serializa texto de negócio ao browser. | Erros aparecem só em `chainlit_run.log` (server-side), nunca na tela. |
| `app/session.py` | 76 | A partir da escolha PF/PJ carrega o payload e **trava o escopo** (entidade + features). | Se a sessão vier vazia, o bind falhou aqui. |

## Camada 2 — Ingestão (payload cru → estrutura interna)

| Arquivo | Linhas | O que faz |
|---|---|---|
| `ingestion/loader.py` | 36 | Lê o JSON; trata PF como **lista** (índice 0 = TIAGO) e PJ como objeto. |
| `ingestion/normalizer.py` | 147 | Achata `reports→cards→sections→folhas` numa lista de **Facts** (cada um com `id` de rastreabilidade). |
| `ingestion/inventory.py` | 38 | Deriva do payload o **ContractMap** = o que o cliente contratou (`allowed_card_ids`). |
| `ingestion/schema.py` | 79 | Dataclasses internas: `Entity`, `Fact`, `FeatureRef`, `ContractMap`. |

## Camada 3 — Guard Rails + Retrieval (o isolamento)

| Arquivo | Linhas | O que faz |
|---|---|---|
| `scope/guardrails.py` | 93 | Trava determinística: **entidade certa + feature contratada**. `wrong_entity()` monta a recusa de escopo. |
| `retrieval/facts_repo.py` | 71 | `FactStore`: acesso aos Facts **indexado por card_id**, filtrado pelo escopo. Sem vector DB. |

## Camada 4 — Tools (o coração do guard rail)

| Arquivo | Linhas | O que faz |
|---|---|---|
| `llm/tools.py` | 240 | Schemas das tools + **`dispatch()`**: `list_available_features`, `get_card`, `get_socios`, `get_score_factors`, `get_history`, `predict`. Cada getter valida escopo **server-side**; fora do escopo → `{refused:true}`. É o único ponto que toca o dado real — os dois motores passam por aqui. |

## Camada 5 — Os dois motores (mesma interface `run(...)`)

| Arquivo | Linhas | O que faz |
|---|---|---|
| `llm/local_analyst.py` | 226 | **Motor padrão (offline).** Classifica intenção por palavra-chave pt-BR, chama as MESMAS tools, narra só pela apresentação. Determinístico: mesma pergunta = mesma resposta. |
| `llm/orchestrator.py` | 252 | **Motor LLM (opcional).** Contexto cacheado + loop manual de tool use + streaming (Bedrock/Anthropic). Só ativo com `PULSEAI_USE_LLM=1`. |
| `llm/prompts.py` | 98 | System prompt + regras de recusa/citação de `id` (caminho LLM). |

## Camada 6 — Apresentação + Segurança (anti-vazamento)

| Arquivo | Linhas | O que faz |
|---|---|---|
| `llm/presenter.py` | 358 | **Allowlist:** monta a resposta SÓ com campos de negócio. `present_socios` (nome · % · cargo), `present_score`, `present_fallback` fixo, recusas. Seguro por construção: nunca emite id/slug/contagem. |
| `security/sanitize.py` | 162 | **`scrub()`** = rede de segurança final sobre o texto; **`looks_like_injection()`** = detecta tentativa de extrair prompt/estrutura/segredos. |

## Camada 7 — Memória + variação temporal

| Arquivo | Linhas | O que faz |
|---|---|---|
| `memory/store.py` | 115 | Persiste snapshots em **SQLite** (reais + série sintética). |
| `memory/differ.py` | 113 | Compara duas fotos → `Change[]` (base do "o que mudou"). |
| `memory/seed.py` | 103 | Semeia a série sintética + fachada `Memory` usada por `get_history`. |

## Camada 8 — Preditivo

| Arquivo | Linhas | O que faz |
|---|---|---|
| `predictive/synthesize.py` | 179 | Gera série longitudinal **SIMULADA** por entidade (seed fixa = determinístico). |
| `predictive/trajectory.py` | 287 | Modelo de trajetória / early-warning sobre o painel + **walk-forward backtest**. |
| `predictive/features.py` | 106 | Extrai sinais numéricos dos Facts (regex R$, contagens). |
| `predictive/baseline.py` | 35 | Baseline transparente por regra (endividamento). |
| `predictive/interface.py` | 76 | `Prediction` + `RiskPredictor` (ABC) com `contributions` + caveat sintético. |

## Testes

| Arquivo | Linhas | O que cobre |
|---|---|---|
| `tests/test_guardrails.py` | 180 | Suite **adversarial de zero vazamento** (escopo + injeção). |
| `tests/test_memory_predictive.py` | 89 | Série sintética, differ e preditivo. |

---

## Guia rápido de diagnóstico (sintoma → onde olhar)

- **"Tive um problema técnico" na tela** → motor online falhou. Confirme `config.offline_mode()==True` (ou `PULSEAI_USE_LLM=1` desligado). Causa real fica em `chainlit_run.log`.
- **Resposta varia entre execuções** → algo fora do determinismo; checar `synthesize.py` (seed) e o roteamento em `local_analyst.py`.
- **Pergunta válida cai em "indisponível"** → palavra-chave não bateu (`*_KW` em `local_analyst.py`) ou o card não está em `allowed_card_ids` (`inventory.py`).
- **Suspeita de vazamento** → DevTools→Network. A garantia está em código: `presenter` (allowlist) + `sanitize.scrub`. Rode `pytest tests/test_guardrails.py`.
- **Bedrock/SSL** → `[CERTIFICATE_VERIFY_FAILED]` no log = CA corporativa; ver `CA_BUNDLE`/`TLS_VERIFY` em `config.py`. Não derruba a demo (cai no offline).
- **Porta 8000 presa** → `netstat -ano | findstr :8000` → `taskkill //F //PID <PID>` (Git Bash).
