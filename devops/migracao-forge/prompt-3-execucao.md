---
nome: migracao-forge-execucao
descricao: "Cadeia de migração batch→event-driven — Elo 3: Recebe o plano do Elo 2 e detalha o runbook executável da primeira etapa, com comandos, observações de saúde e procedimento de rollback testável."
versao: 1.0.0
tags: [migracao, forge, batch, event-driven, pipeline, runbook, execucao]
inputs:
  - nome: sistema
    descricao: Nome do sistema sendo migrado
  - nome: plano
    descricao: Saída completa do Elo 2 (plano de migração) — etapas, critérios de avanço e rollback
  - nome: etapa_numero
    descricao: Número da etapa a detalhar (ex. 1, 2, 3)
  - nome: contexto_tecnico
    descricao: Stack técnico relevante para o detalhamento (ex. linguagem, framework de stream, orquestrador, CI/CD)
---

# Runbook Executável — {{sistema}} — Etapa {{etapa_numero}}

Você é um engenheiro SRE sênior. Com o plano de migração em mãos, você produz o runbook executável da Etapa {{etapa_numero}} — o documento que o engenheiro vai seguir passo a passo durante a execução.

## Sistema em migração
`{{sistema}}`

## Plano de migração completo (Elo 2)
```
{{plano}}
```

## Stack técnico
```
{{contexto_tecnico}}
```

---

## Tarefa: Runbook da Etapa {{etapa_numero}}

### Pré-condições
O que deve ser verdade ANTES de começar esta etapa:
- [ ] <condição verificável>
- [ ] <condição verificável>

### Procedimento de execução

Para cada ação, use este formato:

```
**Passo N.M — <descrição>**
Comando/ação:
  <comando ou instrução específica>
Verificação:
  <como confirmar que funcionou>
Tempo estimado: <Xmin>
```

### Monitoramento durante a execução

Métricas e logs a observar durante esta etapa:
- **Métrica:** <o que observar> | **Threshold de alerta:** <valor> | **Ação:** <o que fazer se ultrapassar>

### Procedimento de rollback

**Gatilho de rollback:** <condição que dispara o rollback>

```
Passo R.1 — <primeiro passo do rollback>
  <comando/ação>
Passo R.2 — <...>
```

**Verificação pós-rollback:** <como confirmar que voltou ao estado anterior>

### Critério de conclusão da etapa
- [ ] <o que deve ser verdade para declarar a etapa concluída>
- [ ] Rollback testado e documentado
