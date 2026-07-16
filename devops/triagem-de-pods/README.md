---
nome: triagem-de-pods
descricao: Analisa um snapshot de cluster Kubernetes (kubectl get pods, describe e logs) e devolve triagem estruturada dos pods problemáticos com causa provável e próxima ação recomendada.
versao: 1.0.0
tags: [kubernetes, sre, triagem, pods, plantao]
inputs:
  - nome: namespace
    descricao: Namespace Kubernetes alvo da triagem (ex.: sentinel-prod)
  - nome: snapshot
    descricao: Saída completa de kubectl get pods, kubectl describe pod e kubectl logs dos pods problemáticos, colada em bloco de texto
---

# triagem-de-pods

## Objetivo

Permite que qualquer plantonista cole o snapshot de um namespace Kubernetes e receba em segundos uma triagem estruturada com causa provável (não apenas o STATUS cru) e próxima ação executável. Elimina a necessidade de o plantonista interpretar manualmente eventos e logs cruzados.

## Casos de uso

- Plantão noturno: pod em CrashLoopBackOff acordou o on-call — roda o prompt antes de escalar
- Handoff de turno: valida estado do cluster antes de passar o bastão
- Pós-deploy: confere se todos os pods subiram corretamente após um rollout
- Investigação proativa: varredura rápida de namespaces antes de janelas de manutenção

## Como usar

1. Colete o snapshot do namespace alvo:
   ```bash
   kubectl get pods -n <namespace>
   kubectl describe pod <pod-problemático> -n <namespace>
   kubectl logs <pod-problemático> -n <namespace> --previous
   ```
2. Cole a saída no parâmetro `{{snapshot}}`
3. Preencha `{{namespace}}` com o nome do namespace
4. Execute o prompt no modelo escolhido

## Exemplo de entrada

```
namespace: sentinel-prod

snapshot:
$ kubectl get pods -n sentinel-prod
NAME                            READY   STATUS             RESTARTS       AGE
sentinel-api-7d9c8b6f4-h4m2t    0/1     CrashLoopBackOff   14 (90s ago)   42m
...
[saída completa do describe e logs]
```

## Exemplo de saída esperada

```
TRIAGEM — sentinel-prod — horário não informado

RESUMO: 1 pod problemático / 4 total

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[CRÍTICO] sentinel-api-7d9c8b6f4-h4m2t
  STATUS ATUAL : CrashLoopBackOff (14 restarts em 42min)
  CAUSA PROVÁVEL: Limite de memória insuficiente — o processo Java excede o heap de 512Mi ao carregar o cache de alertas de 6h
  EVIDÊNCIA    : "out of memory, shutting down process" com heap em 498Mi/512Mi nos logs; Exit Code 137 (OOMKilled) no describe
  PRÓXIMA AÇÃO : Aumentar o memory limit para ≥768Mi ou reduzir o cache de alertas carregado no startup

...
```

## Limitações

- O prompt não coleta dados — o snapshot deve ser fornecido pelo operador. Pods problemáticos sem logs (ex.: init containers que nunca chegaram a logar) terão causa marcada como "logs não disponíveis".
- Snapshots muito grandes (clusters com centenas de pods) podem exceder o contexto do modelo; prefira filtrar para o namespace específico.
- O prompt não distingue múltiplos restarts históricos antigos de restarts recentes — forneça `--previous` nos logs para máxima precisão.
- **Dados sensíveis:** nomes de tenant, hostnames internos e IPs presentes no snapshot devem ser sanitizados antes de enviar a modelos externos. Substitua por `<tenant-id>`, `<internal-host>`, `<ip>`.

## Modelo recomendado

Claude Sonnet 4 ou GPT-4o. A tarefa exige raciocínio de correlação (cruzar três fontes: status, events, logs) — modelos menores tendem a repetir o STATUS sem aprofundar a causa.

## Histórico de versões

| Versão | Data       | Descrição                          |
|--------|------------|------------------------------------|
| 1.0.0  | 2026-05-13 | Versão inicial do playbook Aegis   |
