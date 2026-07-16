# CP05 — Execução: Migração Forge (Cadeia de 3 Prompts)

**Modelos:** Claude Sonnet 4 (Elos 1 e 2), GPT-4o (Elo 3)
**Justificativa:** Os dois primeiros elos exigem raciocínio arquitetural de dependências e riscos. O terceiro elo é geração de runbook técnico detalhado — GPT-4o tem vantagem em saída estruturada com listas de verificação e comandos precisos.

---

## ELO 1 — Diagnóstico do estado atual

**Parâmetros:**
- `sistema`: Forge
- `estado_atual`: pipeline batch com cron a cada 60min, 14 etapas Spark (~40min), data warehouse particionado por hora, ponto frágil de acúmulo em falha; dependentes: Sentinel, Cerebro, billing
- `objetivo_migracao`: consumir do Relay continuamente em pequenos blocos; manter dependentes funcionando; migração incremental com rollback

**Output real do Elo 1:**

```
## Mapa de dependências

| Dependente | O que consome                              | Frequência/latência esperada | Impacto se Forge para >5min |
|------------|-------------------------------------------|------------------------------|-----------------------------|
| Sentinel   | Tabelas agregadas do data warehouse        | Consultas a cada 1-5min      | Dashboards param de atualizar; alertas baseados em métricas agregadas falham |
| Cerebro    | Eventos transformados pelo pipeline Spark  | Indexação contínua           | Buscas retornam dados defasados; lag de até 30min aceitável pelo produto |
| Billing    | Tabelas horárias do data warehouse         | Jobs noturnos (madrugada)    | Relatórios do dia seguinte incorretos; não é impacto imediato mas é impacto de negócio |

## Pontos frágeis do estado atual

| Fragilidade | Condição de gatilho | Impacto atual | Risco na migração |
|-------------|---------------------|---------------|-------------------|
| Acúmulo duplo em falha | Job do cron falha e o próximo ciclo herda o backlog | O próximo job processa 2h de dados em vez de 1h, podendo levar >60min e falhar também (cascata) | No event-driven, uma falha de processamento pode travar o consumer offset — risco de lag crescente sem reprocessamento |
| 14 etapas Spark encadeadas | Falha em qualquer etapa para o pipeline inteiro | Nenhuma etapa parcial é salva; o rollback é reprocessar tudo | A migração precisa decompor as 14 etapas — algumas podem rodar em streaming, outras precisam de microbatch |
| Sem reprocessamento parcial | Falha no meio do lote | O lote inteiro é reprocessado do início | O streaming precisa de checkpointing por partição para não reprocessar tudo em falha |
| Particionamento por hora | Design nativo do data warehouse | Funciona bem para billing e relatórios retroativos | O event-driven grava continuamente — o particionamento horário pode criar muitos arquivos pequenos (small files problem) |

## O que deve ser preservado

1. **Contratos de tabela:** os schemas que o Sentinel e o Cerebro consomem não podem mudar durante a migração — schema evolution deve ser backward-compatible
2. **Granularidade horária do billing:** a tabela final deve continuar com partição por hora, mesmo que a escrita seja contínua
3. **Idempotência:** processar a mesma mensagem duas vezes deve produzir o mesmo resultado (essencial durante a fase de convivência batch + stream)
4. **Ordem de processamento dentro de uma janela horária:** o Sentinel depende de métricas consistentes; mensagens fora de ordem dentro de uma hora podem gerar alertas falsos

## Premissas e incógnitas

**Assumindo como verdade:**
- O Relay retém 4h de mensagens — janela suficiente para absorver falhas durante a transição
- A equipe de dados consegue manter dois pipelines em paralelo por até 4 semanas sem degradação de capacidade
- As 14 etapas Spark podem ser classificadas entre "streamable" (stateless, por evento) e "batch-only" (agregações por janela)
- O data warehouse atual suporta escrita contínua sem lock de partição

**Precisa confirmar antes de começar:**
- Qual é o volume diário de eventos que o Relay produz? (define o throughput do consumer de stream)
- As 14 etapas Spark: quais dependem de janela temporal (precisam de microbatch) vs. quais são stateless?
- O Cerebro indexa diretamente do Forge ou lê do data warehouse? (impacta o ponto de corte da migração)
- Os jobs de billing da Pepper têm SLA de horário? (define a janela de manutenção disponível)
```

---

## ELO 2 — Plano de migração em etapas

**Parâmetros:**
- `sistema`: Forge
- `diagnostico`: saída completa do Elo 1 (acima)
- `objetivo_migracao`: mesmo do Elo 1

**Output real do Elo 2:**

```
## Princípios da migração

1. **Sem big-bang:** nenhuma etapa desliga o batch antes do stream estar validado em produção
2. **Rollback em cada etapa:** cada etapa define explicitamente como voltar ao estado anterior em <30min
3. **Idempotência obrigatória:** o consumer de stream deve ser idempotente antes de qualquer dado ir para o data warehouse
4. **Observabilidade first:** antes de cada etapa, os dashboards de lag, throughput e latência do novo pipeline devem estar funcionando
5. **Zero quebra de contrato:** os schemas das tabelas consumidas por Sentinel, Cerebro e billing só mudam com migration backward-compatible

---

#### Etapa 1 — Instrumentar o pipeline batch atual

**O que muda:** Adicionar métricas de latência por etapa Spark, throughput por janela horária e lag do cron job. Criar dashboards de observabilidade para o pipeline atual no Sentinel.
**O que não muda:** absolutamente nada no processamento — é só observabilidade
**Duração estimada:** 3-5 dias
**Critério de avanço:** 72h de métricas estáveis no dashboard; identificação das etapas Spark "streamable" vs. "batch-only"
**Critério de rollback:** remover os agentes de métricas — sem impacto no pipeline
**Risco principal:** nenhum risco de processamento; risco baixo de overhead de instrumentação

---

#### Etapa 2 — Consumer de stream em modo shadow (sem gravar)

**O que muda:** Implantar o consumer de stream do Relay lendo os eventos em paralelo ao batch, mas sem gravar nada no data warehouse (shadow mode). O batch continua sendo a fonte de verdade.
**O que não muda:** toda a cadeia de dependentes (Sentinel, Cerebro, billing) continua consumindo do batch
**Duração estimada:** 1-2 semanas
**Critério de avanço:** consumer de stream processa 100% dos eventos do Relay por 5 dias consecutivos sem falha; lag do consumer < 30s em horário de pico; idempotência validada com replay de eventos
**Critério de rollback:** desligar o consumer de stream — zero impacto nos dependentes
**Risco principal:** o consumer de stream pode introduzir pressão no Relay; monitorar throughput do Relay

---

#### Etapa 3 — Escrita paralela (batch + stream para tabelas de staging)

**O que muda:** O consumer de stream passa a gravar em tabelas de staging separadas (não nas tabelas de produção). O batch continua gravando nas tabelas de produção. Validar consistência entre staging e produção.
**O que não muda:** dependentes continuam lendo das tabelas de produção (batch)
**Duração estimada:** 1-2 semanas
**Critério de avanço:** discrepância entre tabelas de staging e produção < 0.1% por 3 dias consecutivos; latência de gravação do stream < 5s p99
**Critério de rollback:** parar a escrita de staging; o batch de produção não foi tocado
**Risco principal:** small files problem no data warehouse com escrita contínua — mitigar com compaction job a cada hora

---

#### Etapa 4 — Corte gradual do Cerebro para o stream

**O que muda:** O Cerebro passa a indexar a partir das tabelas de staging do stream (não do batch). O Sentinel e billing continuam no batch.
**O que não muda:** Sentinel e billing seguem consumindo do batch de produção
**Duração estimada:** 3-5 dias
**Critério de avanço:** lag de indexação do Cerebro < 30s por 48h; qualidade de busca validada (sample de queries comparando resultados do stream vs. batch)
**Critério de rollback:** redirecionar o Cerebro de volta para as tabelas de produção do batch (mudança de configuração, sem reindexação completa)
**Risco principal:** dados de busca com lag maior que o aceitável nas primeiras horas após o corte

---

#### Etapa 5 — Corte do Sentinel para o stream

**O que muda:** O Sentinel passa a ler das tabelas do stream. O batch continua rodando como fallback.
**O que não muda:** billing continua no batch; o batch ainda roda em paralelo
**Duração estimada:** 1 semana com monitoramento intensivo
**Critério de avanço:** zero violações de SLA de alerting por 5 dias; p99 de latência de alerta < 60s; zero falsos positivos por lag de dados
**Critério de rollback:** redirecionar o Sentinel de volta para as tabelas de produção do batch (config change, <5min)
**Risco principal:** alertas baseados em janelas temporais podem se comportar diferente com dados em stream — testar todos os tipos de alerta antes do corte

---

#### Etapa 6 — Desligar o batch e promover o stream para produção

**O que muda:** as tabelas de staging do stream se tornam as tabelas de produção; o cron job do batch é desligado; o billing passa para o stream
**O que não muda:** schemas das tabelas (migração foi backward-compatible)
**Duração estimada:** 1-2 dias
**Critério de avanço:** todos os critérios das etapas 3-5 mantidos por 48h após o corte do batch
**Critério de rollback:** religar o cron job do batch (o código continua versionado); reprocessar as últimas 4h do Relay para preencher o gap (dentro da janela de retenção)
**Risco principal:** o billing da Pepper depende de particionamento horário consistente — validar que a compaction job do stream produz exatamente a mesma estrutura de partição

---

## Estratégia de convivência batch + stream

**Evitando duplicação:** cada evento tem um ID único do Relay. O consumer de stream usa esse ID como chave de deduplicação ao gravar no data warehouse (INSERT ... ON CONFLICT DO NOTHING ou equivalente). Durante as etapas 3-5, o batch e o stream gravam em tabelas diferentes — não há conflito.

**Como os dependentes consomem durante a transição:**
- Cerebro: muda para stream na Etapa 4 — antes disso, batch
- Sentinel: muda para stream na Etapa 5 — antes disso, batch
- Billing: muda para stream apenas na Etapa 6 (última) — mínimo de exposição ao risco

**Quando e como o batch é desligado com segurança:**
O cron job do batch só é desligado na Etapa 6, após todos os dependentes terem migrado e validado 48h de operação no stream. O código do batch é mantido no repositório por 30 dias pós-desligamento como fallback de emergência.

## Critérios de sucesso da migração completa

1. **Latência de ingestão:** p99 do tempo entre evento no Relay e dado disponível no data warehouse < 30s (vs. até 60min no batch)
2. **Lag do consumer:** consumer de stream com lag < 10s em horário de pico
3. **SLAs mantidos:** zero violações de SLA do Sentinel (60s) e do Forge (15min) por 30 dias pós-migração
4. **Billing correto:** partições horárias do data warehouse com mesma granularidade e completude do batch
5. **Cron job desligado:** forge-batch-ingest não roda há ≥30 dias
6. **Nenhum reprocessamento de emergência:** zero ativações do fallback batch nos 30 dias finais
```

---

## ELO 3 — Runbook executável (Etapa 2: shadow mode)

**Parâmetros:**
- `sistema`: Forge
- `plano`: saída do Elo 2 (acima)
- `etapa_numero`: 2
- `contexto_tecnico`: Apache Spark Structured Streaming, Apache Kafka (Relay), PostgreSQL (data warehouse), Argo CD (CD), Kubernetes

**Output real do Elo 3 (resumido para a Etapa 2):**

```
## Runbook — Forge — Etapa 2: Consumer de Stream em Shadow Mode

### Pré-condições
- [ ] Etapa 1 concluída: métricas do pipeline batch funcionando no Sentinel por ≥72h
- [ ] Etapa Spark "streamable" mapeadas e documentadas
- [ ] Consumer de stream codificado, revisado e imagem Docker publicada no registry
- [ ] Tópico Kafka do Relay confirmado com retenção ≥4h
- [ ] Namespace forge-stream criado no cluster Kubernetes

### Procedimento de execução

**Passo 2.1 — Deploy do consumer de stream em shadow mode**
Comando/ação:
  kubectl apply -f k8s/forge-stream-shadow.yaml -n forge-stream
  # O manifesto deve ter a variável SHADOW_MODE=true para inibir escrita no DW
Verificação:
  kubectl get pods -n forge-stream -w
  # Aguardar STATUS=Running para todos os pods do consumer
Tempo estimado: 5min

**Passo 2.2 — Confirmar leitura do Relay**
Comando/ação:
  kubectl exec -n forge-stream deploy/forge-stream-consumer \
    -- kafka-consumer-groups.sh \
    --bootstrap-server relay-kafka:9092 \
    --describe --group forge-stream-shadow
Verificação:
  # LAG deve estar caindo (não crescendo); offset CURRENT-OFFSET > 0
Tempo estimado: 2min

**Passo 2.3 — Validar idempotência com replay de 1h**
Comando/ação:
  # Resetar o offset do consumer para 1h atrás e deixar reprocessar
  kubectl exec -n forge-stream deploy/forge-stream-consumer \
    -- kafka-consumer-groups.sh \
    --bootstrap-server relay-kafka:9092 \
    --reset-offsets --group forge-stream-shadow \
    --to-datetime $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S.000Z) \
    --topic relay-events --execute
Verificação:
  # Contar eventos processados antes e depois do replay
  # Os totais devem ser idênticos (idempotência confirmada)
Tempo estimado: 15-30min dependendo do volume

### Monitoramento durante a execução

| Métrica | Threshold de alerta | Ação |
|---------|--------------------|----|
| consumer lag (forge-stream-shadow) | >60s por >5min | Verificar logs do consumer; escalar se crescendo |
| CPU do consumer pod | >80% sustained | Aumentar replicas ou resources.limits.cpu |
| throughput do Relay | queda >20% | Verificar se o consumer está causando pressão |
| erros no consumer | >1 erro/min | Parar o consumer e investigar logs |

### Procedimento de rollback

**Gatilho:** consumer causando pressão no Relay (throughput caindo >20%) ou erros persistentes

Passo R.1 — Escalar consumer para zero
  kubectl scale deploy/forge-stream-consumer -n forge-stream --replicas=0
Passo R.2 — Confirmar que o Relay voltou ao normal
  # Verificar throughput do Relay no dashboard do Sentinel — deve voltar em <2min

**Verificação pós-rollback:** throughput do Relay estável; pipeline batch rodando normalmente (kubectl get cronjobs -n forge-prod)

### Critério de conclusão da etapa 2
- [ ] Consumer de stream ativo por ≥5 dias consecutivos sem restart não-planejado
- [ ] Lag do consumer < 30s em todos os horários de pico monitorados
- [ ] Idempotência validada via replay de 1h (Passo 2.3)
- [ ] Rollback testado e documentado (executado em ambiente de staging)
- [ ] Dashboard de observabilidade do stream aprovado pelo Sam Wilson
```

---

## Curadoria

**Decisão de arquitetura da cadeia:** O problema de migrar um pipeline batch para event-driven tem três fases cognitivas distintas que não cabem bem em um único prompt: entender o que existe e o que não pode quebrar (Elo 1), planejar como mudar sem quebrar (Elo 2), e detalhar como executar a mudança (Elo 3). Um prompt único produzia um plano genérico de "substitua o cron job por Kafka Streams" sem mencionar a convivência batch+stream, os contratos do billing, ou o small files problem.

**Meta-prompting:** O Elo 2 foi o mais refinado. A primeira versão omitia completamente a estratégia de convivência — o modelo ia direto das etapas para os critérios de sucesso. A instrução "Durante a transição, os dois modos coexistirão — descreva como" foi o que fixou a seção mais crítica do plano.

**Refinamento do Elo 3:** A primeira versão produzia runbook sem os passos de validação de idempotência. A instrução "para cada ação, inclua verificação e tempo estimado" melhorou muito a executabilidade. O passo 2.3 (replay de 1h) surgiu da segunda iteração após pedir ao modelo para identificar o que o runbook não cobria.
