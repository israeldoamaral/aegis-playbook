# Aegis Prompt Playbook

Biblioteca de prompts parametrizáveis do time de engenharia da Aegis — versionada, testada e tratada como código.

## Estrutura

```
aegis-playbook/
├── .github/
│   └── workflows/
│       └── prompt-ci.yml          # Pipeline CI — avalia prompts a cada alteração
├── devops/
│   ├── triagem-de-pods/           # CP01 — Triagem de saúde de pods Kubernetes
│   │   ├── prompt.md
│   │   ├── README.md
│   │   └── promptfooconfig.yaml
│   ├── nota-de-triagem/           # CP02 — Nota de triagem padronizada de alertas
│   │   ├── prompt.md
│   │   ├── README.md
│   │   └── promptfooconfig.yaml
│   ├── causa-raiz/                # CP03 — Análise de causa-raiz (config + métricas + logs)
│   │   ├── prompt.md
│   │   ├── README.md
│   │   └── promptfooconfig.yaml   # Gate LLM-as-judge (rubrica 4 critérios, corte ≥6)
│   ├── backpressure-relay/        # CP04 — Decisão de estratégia de backpressure
│   │   ├── prompt.md
│   │   ├── README.md
│   │   └── promptfooconfig.yaml   # Gate LLM-as-judge
│   ├── migracao-forge/            # CP05 — Cadeia de migração batch→event-driven
│   │   ├── prompt-1-diagnostico.md
│   │   ├── prompt-2-plano.md
│   │   ├── prompt-3-execucao.md
│   │   ├── README.md
│   │   └── promptfooconfig.yaml   # Gate LLM-as-judge (avalia Elo 2)
│   └── networkpolicy-sentinel/    # CP06 — Hardening de NetworkPolicy Kubernetes
│       ├── prompt.md
│       ├── README.md
│       └── promptfooconfig.yaml
└── docs/
    ├── execucoes/                 # Outputs reais dos prompts nos exemplos do desafio
    │   ├── cp01-triagem-pods.md
    │   ├── cp02-nota-triagem.md
    │   ├── cp03-causa-raiz.md
    │   ├── cp04-backpressure.md
    │   ├── cp05-migracao-forge.md
    │   ├── cp06-networkpolicy.md
    │   └── evidencia/              # Evidência real de `promptfoo eval` (CLI local + run do CI)
    │       ├── README.md           # Achados, causas-raiz dos bugs e resultado por suíte
    │       ├── nota-de-triagem.json
    │       ├── triagem-de-pods.json
    │       ├── networkpolicy-sentinel.json
    │       ├── causa-raiz.json
    │       ├── backpressure-relay.json
    │       └── migracao-forge.json
    └── curadoria.md               # Decisões técnicas e refinamentos de cada checkpoint
```

## Convenções

- **Uma pasta por prompt**, nomeada pelo resultado (não pela técnica)
- **`prompt.md`**: frontmatter YAML + texto do prompt com `{{placeholders}}`
- **`README.md`**: documentação humana — objetivo, casos de uso, limitações, modelo recomendado
- **`promptfooconfig.yaml`**: testes automatizados — determinísticos ou LLM-as-judge
- **Versionamento semver** no campo `versao` do frontmatter; commits semânticos com escopo

## Commits semânticos

```
feat(devops): adiciona prompt de triagem de pods
fix(devops): corrige regex de handle @time na nota de triagem
test(devops): adiciona assert de latência no networkpolicy
docs(devops): atualiza README da causa-raiz com limitações de contexto
```

## Pipeline CI

O workflow `.github/workflows/prompt-ci.yml` roda a cada PR ou push em `main`:

| Job | O que testa | Quando roda |
|-----|-------------|-------------|
| `deterministic-tests` | nota-de-triagem, triagem-de-pods, networkpolicy-sentinel | Todo PR e push |
| `llm-judge-gate` | causa-raiz, backpressure-relay, migracao-forge | Push para `main` apenas |
| `comment-pr` | Comenta resultado no PR | Todo PR |

**Secrets necessários:** `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`

## Índice de prompts

| Prompt | Tags | Versão | Tipo de teste |
|--------|------|--------|---------------|
| [triagem-de-pods](devops/triagem-de-pods/) | kubernetes, sre, triagem | 1.0.0 | Determinístico |
| [nota-de-triagem](devops/nota-de-triagem/) | alerting, padrao, handoff | 1.0.0 | Determinístico |
| [causa-raiz](devops/causa-raiz/) | rca, degradacao, elasticsearch | 1.0.0 | LLM-as-judge |
| [backpressure-relay](devops/backpressure-relay/) | backpressure, decisao-tecnica | 1.0.0 | LLM-as-judge |
| [migracao-forge](devops/migracao-forge/) | migracao, batch, event-driven | 1.0.0 | LLM-as-judge |
| [networkpolicy-sentinel](devops/networkpolicy-sentinel/) | kubernetes, seguranca, hardening | 1.0.0 | Determinístico |
