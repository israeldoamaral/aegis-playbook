---
nome: causa-raiz
descricao: Analisa um pacote de três artefatos (configuração de infraestrutura, métricas temporais e logs de aplicação) e raciocina até a causa-raiz de uma degradação, separando causas de sintomas e propondo ação proporcional.
versao: 1.0.0
tags: [rca, causa-raiz, degradacao, elasticsearch, sre, analise]
inputs:
  - nome: sistema
    descricao: Nome do sistema degradado (ex. Cerebro, Forge, Relay)
  - nome: artefato_config
    descricao: Arquivo de configuração de infraestrutura do sistema (YAML, TOML ou equivalente), versionado no repositório de infra
  - nome: artefato_metricas
    descricao: Tabela de métricas temporais cobrindo a janela do incidente (timestamp + colunas de performance), extraída do dashboard de observabilidade
  - nome: artefato_logs
    descricao: Trecho de logs da aplicação cobrindo a mesma janela das métricas, coletado via kubectl logs ou equivalente
---

# causa-raiz

## Objetivo

Guia o modelo por um raciocínio estruturado de cinco passos para chegar à causa-raiz de uma degradação de sistema, cruzando configuração, métricas e logs. O prompt força a separação explícita entre causas e sintomas e exige honestidade epistêmica sobre o que os dados não permitem concluir.

## Decisão de método

O prompt usa **Chain-of-Thought explícito com passos numerados**: o modelo é obrigado a mostrar o raciocínio em cada etapa antes de chegar à conclusão. Isso evita o padrão mais comum de análise superficial — listar os sintomas do log e chamá-los de causa-raiz.

A separação obrigatória de causa × sintoma no Passo 2 é o diferencial: sem ela, o modelo tende a tratar "cache hit caindo" como causa quando é consequência de heap saturado.

O Passo 5 (honestidade epistêmica) existe para que o output seja utilizável em decisões reais — o plantonista precisa saber o que ainda precisa investigar.

## Casos de uso

- Incidente ativo: degradação em curso, artefatos coletados pelo plantão, escalonamento para engenharia sênior
- Pós-mortem: análise após estabilização para identificar causa estrutural
- Revisão de capacidade: verificar se a configuração atual suporta crescimento projetado

## Como usar

1. Colete os três artefatos:
   - Config: arquivo de infra do sistema (ex.: `cerebro.yaml`)
   - Métricas: tabela exportada do Sentinel cobrindo a janela do incidente
   - Logs: `kubectl logs <pod> --since=2h` ou equivalente
2. **Sanitize dados sensíveis** antes de enviar a modelos externos:
   - Nomes de tenant → `<tenant-id>`
   - Hostnames internos → `<internal-host>`
   - IPs → `<ip-interno>`
3. Preencha os quatro parâmetros e execute o prompt

## Exemplo de entrada (resumido)

```
sistema: Cerebro

artefato_config:
cerebro:
  jvm_heap: 8g
  reindex_job:
    schedule: "0 2 * * *"
    avg_duration_min: 90
...

artefato_metricas:
timestamp              search_p99_ms   heap_used_pct
2026-05-13 08:00 UTC   850             61
2026-05-13 10:00 UTC   6700            94
...

artefato_logs:
[08:02] reindex task progress: 38%
[09:58] CircuitBreakingException: heap 7.9gb/8gb
...
```

## Limitações

- O prompt assume que os três artefatos cobrem a mesma janela temporal. Se as fontes estiverem dessincronizadas, a linha do tempo do Passo 1 ficará imprecisa.
- Logs muito longos podem exceder o contexto — filtre para a janela relevante antes de colar.
- A hipótese de causa-raiz é probabilística, não determinística. O Passo 5 documenta as incertezas restantes.
- **Dados sensíveis:** configurações de infraestrutura podem conter credenciais ou endpoints internos. Remova-os antes de enviar ao modelo.

## Modelo recomendado

Claude Sonnet 4 ou GPT-4o. A tarefa exige raciocínio multi-documento de longa cadeia — modelos menores tendem a pular passos ou confundir causa com sintoma. A qualidade desta saída é avaliada pelo gate LLM-as-judge (ver `promptfooconfig.yaml`).

## Histórico de versões

| Versão | Data       | Descrição                          |
|--------|------------|------------------------------------|
| 1.0.0  | 2026-05-13 | Versão inicial do playbook Aegis   |
