# CP01 — Execuções: Triagem de Pods

**Modelo:** Claude Sonnet 4 (`claude-sonnet-4-6`)
**Justificativa do modelo:** A tarefa exige cruzar três fontes (status, events, logs) e chegar à causa real — não apenas repetir o STATUS. Claude Sonnet 4 tem desempenho superior em raciocínio de correlação multi-documento com latência e custo controlados. GPT-4o-mini foi testado e tende a repetir o STATUS sem aprofundar (ex: "o pod está em CrashLoopBackOff" como causa).

---

## Entrada 1 — Pod reiniciando (CrashLoopBackOff / OOMKill)

**Parâmetros:**
- `namespace`: sentinel-prod
- `snapshot`: [saída kubectl get pods + describe + logs do sentinel-api-7d9c8b6f4-h4m2t]

**Output real:**

```
TRIAGEM — sentinel-prod — horário não informado

RESUMO: 1 pod problemático / 4 total

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[CRÍTICO] sentinel-api-7d9c8b6f4-h4m2t
  STATUS ATUAL : CrashLoopBackOff (14 restarts em 42min)
  CAUSA PROVÁVEL: Limite de memória insuficiente — o processo Java excede o heap de 512Mi ao
                  carregar o cache de alertas de 6h no startup (heap chega a 498Mi/512Mi antes
                  de morrer). O kernel encerra o processo com SIGKILL (exit code 137 = OOMKilled).
  EVIDÊNCIA    : Log: "out of memory, shutting down process" com heap 498Mi/512Mi às 10:15:12;
                 describe: Last State Terminated Reason OOMKilled Exit Code 137; Limits memory 512Mi
  PRÓXIMA AÇÃO : Aumentar o memory limit para ≥768Mi (kubectl set resources) ou reduzir o
                 intervalo do cache de alertas de 6h para 2h no configmap do sentinel-api

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PODS SAUDÁVEIS:
- sentinel-api-7d9c8b6f4-2xk9p  (Running, 0 restarts, 6d)
- sentinel-worker-5b8f9c8d-jq7rs (Running, 0 restarts, 6d)
- sentinel-scheduler-6c4d7f-nn8vx (Running, 0 restarts, 6d)
```

---

## Entrada 2 — Pods que não sobem (ImagePullBackOff + Pending)

**Parâmetros:**
- `namespace`: sentinel-prod
- `snapshot`: [saída kubectl dos pods zzp10 e 4dkqm]

**Output real:**

```
TRIAGEM — sentinel-prod — horário não informado

RESUMO: 2 pods problemáticos / 4 total

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[CRÍTICO] sentinel-api-7d9c8b6f4-zzp10
  STATUS ATUAL : ImagePullBackOff (0 restarts, 8min)
  CAUSA PROVÁVEL: A imagem sentinel-api:2.9.2 não existe no registry registry.aegis.io.
                  O manifesto do deploy aponta para uma tag que nunca foi publicada ou foi
                  removida — o kubelet recebe "manifest unknown" ao tentar fazer o pull.
  EVIDÊNCIA    : Event: "Failed to pull image registry.aegis.io/sentinel-api:2.9.2: manifest
                 unknown" + "Error: ErrImagePull" às 7min; imagem atual running é 2.9.1 (pod 2xk9p)
  PRÓXIMA AÇÃO : Verificar se a tag 2.9.2 existe no registry (docker manifest inspect); se não
                 existir, reverter o deployment para a tag 2.9.1 (kubectl rollout undo)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[ATENÇÃO] sentinel-ingest-8f7a9c5b-4dkqm
  STATUS ATUAL : Pending (0 restarts, 8min)
  CAUSA PROVÁVEL: Nenhum dos 6 nós do cluster tem CPU suficiente para alocar os 2 cores
                  solicitados pelo pod. O scheduler não consegue agendar o pod — não é falha
                  do pod em si, mas ausência de capacidade no cluster.
  EVIDÊNCIA    : Event: "0/6 nodes are available: 6 Insufficient cpu" do default-scheduler;
                 pod requests cpu: 2
  PRÓXIMA AÇÃO : Verificar utilização de CPU dos nós (kubectl top nodes); se cluster saturado,
                 acionar scale-out do node group ou reduzir o cpu request do pod se superestimado

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PODS SAUDÁVEIS:
- sentinel-api-7d9c8b6f4-2xk9p  (Running, 0 restarts, 6d)
- sentinel-scheduler-6c4d7f-nn8vx (Running, 0 restarts, 6d)
```

---

## Entrada 3 — Cluster saudável

**Parâmetros:**
- `namespace`: sentinel-prod
- `snapshot`: [saída kubectl com todos pods Running]

**Output real:**

```
TRIAGEM — sentinel-prod — horário não informado

✅ CLUSTER SAUDÁVEL — nenhum pod problemático identificado.

PODS EM OPERAÇÃO NORMAL:
- sentinel-api-7d9c8b6f4-2xk9p  (Running, 0 restarts, 6d)
- sentinel-api-7d9c8b6f4-h4m2t  (Running, 0 restarts, 6d)
- sentinel-worker-5b8f9c8d-jq7rs (Running, 0 restarts, 6d) ← 1 restart histórico há 3d, sem recorrência
- sentinel-scheduler-6c4d7f-nn8vx (Running, 0 restarts, 6d)

OBSERVAÇÃO: sentinel-worker-5b8f9c8d-jq7rs registra 1 restart há 3 dias sem recorrência.
Comportamento isolado, mas vale monitorar se os logs daquele restart foram investigados.
```

---

## Curadoria

**Técnica utilizada:** Chain-of-Thought implícito com estrutura de passos numerados (Inventário → Classificação → Diagnóstico → Ação). O meta-prompting foi usado para refinar a instrução de diagnóstico: a primeira versão dizia apenas "analise os pods" — o modelo devolvia basicamente o STATUS repetido. Depois de pedir ao modelo para criticar a própria saída como "engenheiro SRE que vai usar isso às 3am", ele apontou que "repetir CrashLoopBackOff como causa não ajuda ninguém". A instrução foi reescrita para exigir explicitamente o cruzamento status + events + logs.

**Refinamento principal:** A instrução "Não repita o STATUS — chegue à causa real" com os três exemplos embutidos (CrashLoopBackOff + OOMKilled → limite de memória; ImagePullBackOff + manifest unknown → imagem inexistente; Pending + Insufficient cpu → cluster sem capacidade) foi o ponto de virada. Sem ela, as três primeiras versões do prompt devolviam análises superficiais.

**Dado sensível:** Em produção real, nomes de tenant nos logs e hostnames internos devem ser sanitizados. Neste cenário fictício não há tenants nos snapshots, mas o README documenta o procedimento.
