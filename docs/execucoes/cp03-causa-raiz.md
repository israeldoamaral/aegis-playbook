# CP03 — Execução: Análise de Causa-Raiz (Cerebro)

**Modelo:** Claude Sonnet 4 (`claude-sonnet-4-6`)
**Justificativa do modelo:** Análise de causa-raiz exige raciocínio de correlação entre três fontes com cadeia causal longa. Claude Sonnet 4 demonstrou melhor desempenho no Passo 2 (separação causa × sintoma) — modelos menores tendem a tratar "cache hit caindo" como causa independente em vez de consequência do heap saturado.

**Sanitização prévia:** Os artefatos originais do desafio não contêm dados de tenant nos logs (apenas nomes de índice como `logs-2026.05` e nomes de nós como `cerebro-node-3`). Em produção real, hostnames específicos de nós seriam substituídos por `<node-N>` antes de enviar a modelos externos.

---

## Parâmetros utilizados

- `sistema`: Cerebro
- `artefato_config`: cerebro.yaml (jvm_heap: 8g, reindex_job schedule 02:00, avg_duration 90min)
- `artefato_metricas`: tabela de 5 pontos 08:00–10:00 UTC
- `artefato_logs`: trecho de logs do cerebro-node-3 08:02–10:05 UTC

---

## Output real

```
## Causa-Raiz — Cerebro

### Linha do tempo

| Horário (UTC)   | Evento                                                    | Fonte   |
|-----------------|-----------------------------------------------------------|---------|
| 02:00           | Job de reindexação inicia (agendado, esperado terminar ~03:30) | Config |
| 08:02           | Reindex em apenas 38% (3.8M/10M docs) — 6h após início   | Log     |
| 08:00           | search_p99 já em 850ms; heap em 61%                       | Métrica |
| 08:14           | GC young com pausa de 620ms — heap começando a pressionar | Log     |
| 08:30           | search_p99 sobe para 1100ms; heap em 68%                  | Métrica |
| 08:41           | IndexingMemoryController ativa throttle no shard 7        | Log     |
| 09:00           | search_p99 em 2300ms; indexed_docs/s sobe para 9800 (+133%) | Métrica |
| 09:03           | Write thread pool em 150/200                              | Log     |
| 09:12           | GC old com pausa de 1.1s; heap em 6.3gb                   | Log     |
| 09:20           | Reindex ainda em 40% (4.0M/10M) — praticamente parado    | Log     |
| 09:30           | search_p99 em 4100ms; heap em 88%; cache hit em 41%       | Métrica |
| 09:31           | Circuit breaker em 86%, "approaching limit"               | Log     |
| 09:44           | Slow query: 2380ms no shard 7                             | Log     |
| 09:58           | Thread pool cheio (200/200), rejeitando bulk              | Log     |
| 09:58           | GC old: 1.8s de pausa, heap em 7.6gb → 7.4gb após GC     | Log     |
| 09:58           | Circuit breaker dispara a 96% do heap                     | Log     |
| 09:58           | Cache hit_ratio cai para 0.29; buscas parciais (11/12)    | Log     |
| 10:00           | search_p99 em 6700ms; heap em 94%; cache hit em 29%       | Métrica |
| 10:01           | CircuitBreakingException: heap quase no teto (7.9gb/8gb)  | Log     |
| 10:03           | 1284 bulk requests rejeitados em 5min                     | Log     |
| 10:05           | all shards failed em 3 de cada 20 queries                 | Log     |

---

### Causas × Sintomas

| Item observado                        | Causa ou consequência? |
|---------------------------------------|------------------------|
| search_p99 subindo de 850ms → 6700ms | **Consequência** — resultado direto da pressão no heap e do circuit breaker |
| cache hit caindo de 74% → 29%        | **Consequência** — com heap saturado, o GC ejeta o cache para liberar memória |
| indexed_docs/s subindo de 4200 → 12400 | **Gatilho amplificador** — provável pico de ingestão normal de manhã que encontrou heap já pressionado pelo reindex |
| GC old com pausas crescentes          | **Sintoma** do heap pressionado, **causa** da degradação de latência (STW pauses) |
| Thread pool cheio (200/200)           | **Consequência** — com heap saturado e GC frequente, o processamento de indexação desacelera e a fila enche |
| Circuit breaker disparando            | **Consequência** — mecanismo de proteção ativado quando heap ultrapassa o threshold |
| **Reindexação travada em 41% às 09:58** | **CAUSA RAIZ** — deveria ter terminado às ~03:30; ainda consumindo heap 8h depois |

---

### Hipótese de causa-raiz

**O job de reindexação agendado para 02:00, que deveria terminar em ~90min (03:30), ainda estava
em apenas 41% de progresso às 09:58 — mais de 8 horas após o início, com progresso praticamente
nulo entre 09:20 (40%) e 09:58 (41%).**

A reindexação é uma operação de escrita intensiva que mantém buffers de indexação e segmentos
temporários na JVM. Com o job travado e sem terminar, esses buffers permaneceram ocupados
acumulativamente ao longo da manhã. Quando o volume de ingestão normal do horário comercial
começou (~09:00, visible no pico de indexed_docs/s de 9800 → 12400), o heap não tinha espaço
para absorver a nova carga.

**Cadeia causal:**
1. Reindex inicia às 02:00 e trava — progresso quase nulo após 08:00 (38% → 41% em ~2h)
2. Heap permanece pressionado pelo reindex (61% às 08:00, subindo continuamente)
3. Ingestão do horário comercial aumenta (~09:00), adicionando pressão adicional ao heap
4. GC old generation passa a ter pausas longas (1.1s → 1.8s) — stop-the-world afeta latência de busca
5. IndexingMemoryController ativa throttle no shard 7 → write thread pool começa a encher
6. Com heap em 88%+, o GC ejeta o query cache → cache hit despenca de 41% para 29%
7. Mais queries sem cache → mais memória consumida por query → heap sobe para 94-96%
8. Circuit breaker dispara → buscas retornam resultados parciais ou falham
9. Thread pool full → bulk requests rejeitados → EsRejectedExecutionException

**Evidências que sustentam esta hipótese:**
- Log 08:02: reindex em 38% às 08:02; Log 09:20: ainda 40%; Log 09:58: 41% — o job praticamente
  não avançou em 2h de observação
- A config define `avg_duration_min: 90` — o job deveria ter terminado antes das 04:00
- A correlação entre `indexed_docs_per_s` subindo (09:00) e `heap_used_pct` acelerando é precisa:
  o heap sobe de 68% para 79% exatamente quando a ingestão quase dobra
- O cache hit começa a cair (09:00: 58%) antes do circuit breaker disparar — sinal de que o GC
  já ejeta o cache como consequência da pressão de memória

---

### Ações recomendadas

**Imediata (agora):**
Parar o job de reindexação travado: `POST /_tasks/<task_id>/_cancel` onde task_id é 88123
(visível nos logs). Isso libera os buffers de indexação do heap imediatamente. Monitorar
heap_used_pct por 15min — deve cair abaixo de 70% após GC liberarem o espaço.
Se o circuit breaker não resetar automaticamente, forçar reset via API.

**Estrutural (próximos dias):**
1. Investigar por que o reindex de 10M docs levou mais de 8h em vez de 90min — possível
   aumento de volume, falha silenciosa no job, ou throttle por outra operação concorrente
2. Mover o schedule do reindex para 00:00 com janela de no máximo 3h, com kill automático
   se não concluir (cron com timeout): `schedule: "0 0 * * *"` + `timeout_min: 180`
3. Avaliar aumentar `jvm_heap` de 8g para 12g ou mais, dado o volume atual de ingestão
4. Adicionar alerta no Sentinel: reindex_job ainda rodando após `avg_duration_min * 2` = 3h

---

### Limites da análise

**O que os dados não permitem concluir:**
- **Por que o reindex travou:** os logs mostram progresso praticamente nulo, mas não a causa —
  pode ser throttle por pressão de memória (loop de causa e efeito), falha silenciosa no job,
  ou aumento de volume de dados a indexar. Seria necessário ver os logs do job completo desde 02:00.
- **O que causou o pico de indexed_docs/s às 09:00:** pode ser ingestão normal de horário comercial
  ou um spike pontual de algum tenant. Precisa de breakdown por tenant.
- **Estado atual:** os dados cobrem até 10:05. Não sabemos se o cluster se recuperou sozinho
  ou se o circuit breaker está aberto no momento desta análise.

**Hipóteses descartadas:**
- Falha de hardware no cerebro-node-3: descartada porque todos os sintomas são de pressão de
  memória da JVM, não de I/O ou rede. Outros nós não aparecem nos logs com erros equivalentes.
- Problema de sharding (12 shards, 1 réplica): descartado — a degradação está concentrada
  no shard 7, que é exatamente o shard onde o reindex estava ativo (throttle e slow query).
```

---

## Curadoria

**Técnica:** Chain-of-Thought explícito com 5 passos obrigatórios. O diferencial é o Passo 2 (separação causa × sintoma em tabela) — sem ele, modelos tendem a listar "cache hit caindo" e "latência subindo" como causas paralelas, quando são efeitos do mesmo problema.

**Meta-prompting:** A primeira versão do prompt não tinha o Passo 5 (honestidade epistêmica). O modelo gerava análises confiantes que afirmavam "o reindex falhou por aumento de volume" sem evidência nos dados. Após adicionar o Passo 5, ele passou a distinguir o que está nos dados ("reindex travado") do que precisa ser investigado ("por que travou").

**Refinamento:** A instrução "Não pule direto para a conclusão" foi adicionada após a segunda iteração, quando o modelo produzia um parágrafo de causa-raiz sem mostrar a linha do tempo. A linha do tempo em formato de tabela (horário + evento + fonte) foi o elemento que mais melhorou a qualidade — força o modelo a cruzar as três fontes explicitamente.
