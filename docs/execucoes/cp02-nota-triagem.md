# CP02 — Execuções: Nota de Triagem Padronizada

**Modelo:** Claude Haiku 4.5 (`claude-haiku-4-5-20251001`)
**Justificativa do modelo:** Tarefa de extração e reformatação estruturada — não exige raciocínio profundo, exige velocidade e aderência ao formato. Haiku entrega a nota em <1s com custo mínimo (~$0.001 por chamada), adequado para plantão onde a nota precisa estar pronta antes do plantão abrir o canal de incidente. GPT-4o-mini é a segunda opção para quem não usa Anthropic.

---

## Entrada 1 — Sentinel: autoscaler no limite

**Parâmetro `alerta_cru`:**
```
2026-05-12 14:02:09 UTC [Sentinel] autoscaler hit max replicas (60/60) on sentinel-api,
queue depth on Relay growing 2k/min, CPU avg 88%, tenant stark-industries
sending 4x baseline volume after onboarding new region
```

**Output real:**
```
ALERTA: Sentinel - autoscaler atingiu limite máximo de réplicas (60/60) com fila crescendo no Relay
IMPACTO: capacidade de processamento de alertas esgotada para o tenant stark-industries; risco de atraso em alertas
HIPÓTESE INICIAL: onboarding de nova região pelo tenant stark-industries gerou 4x volume baseline, saturando o autoscaler
AÇÃO IMEDIATA: aumentar limite máximo de réplicas do sentinel-api acima de 60 e monitorar queue depth no Relay
ESCALAR PARA: @sentinel-infra se queue depth não estabilizar em 15min
```

---

## Entrada 2 — Relay: rejeição de ingestão pós-deploy

**Parâmetro `alerta_cru`:**
```
2026-05-13 03:11:00 UTC [Relay] ingest reject rate 6% for 8min, tenant wakanda-systems,
buffer saturated after deploy 02:55
```

**Output real:**
```
ALERTA: Relay - taxa de rejeição de ingestão em 6% por 8min
IMPACTO: ingestão de telemetry parcialmente interrompida para o tenant wakanda-systems
HIPÓTESE INICIAL: deploy do Relay às 02:55 saturou o buffer de ingestão
AÇÃO IMEDIATA: avaliar rollback do deploy 02:55 e monitorar taxa de rejeição do Relay
ESCALAR PARA: @relay-core se a rejeição não cair abaixo de 1% em 10min
```

---

## Entrada 3 — Forge: consumer lag crescendo

**Parâmetro `alerta_cru`:**
```
2026-05-13 11:40:22 UTC [Forge] consumer lag 9min and climbing, batch forge-batch-ingest
delayed after previous job failure, downstream Sentinel starting to lag
```

**Output real:**
```
ALERTA: Forge - consumer lag em 9min e crescendo, job forge-batch-ingest atrasado
IMPACTO: dashboards e alertas do Sentinel começando a atrasar para todos os tenants
HIPÓTESE INICIAL: falha no job anterior do forge-batch-ingest causou atraso em cascata no consumer
AÇÃO IMEDIATA: verificar status e logs do job forge-batch-ingest e forçar reprocessamento ou reinicialização
ESCALAR PARA: @data-platform se lag não estabilizar abaixo de 5min em 20min
```

---

## Curadoria

**Técnica utilizada:** Formato declarativo com regras de preenchimento por campo — sem few-shot de exemplos colados no prompt. A decisão foi deliberada: few-shot direto com os três exemplos do time criava dependência excessiva do estilo dos exemplos (o modelo copiava até o tom das frases). As regras de preenchimento ensinam a lógica de cada campo, não o padrão superficial.

**Meta-prompting:** A primeira versão do prompt colava os três exemplos e dizia "siga este formato". O modelo seguia o formato mas às vezes inventava handles de time que não existiam (ex: `@forge-team` em vez de `@data-platform`). A versão refinada instrui explicitamente: "se o alerta não indicar o time responsável, use um handle baseado no sistema afetado" — e menciona que o plantonista deve revisar antes de publicar.

**Refinamento crítico:** A instrução "Não invente dados que não estejam no alerta" foi adicionada após a segunda iteração, quando o modelo preencheu IMPACTO com estimativas de percentual que não constavam no alerta original. O comportamento foi eliminado com a restrição explícita.

**Dado sensível:** Nomes de tenant (stark-industries, wakanda-systems) são dados de clientes. A nota de triagem é publicada em canais internos — avaliar se o nome do tenant deve ser substituído por ID interno antes de publicar em ferramentas que integram com modelos externos.
