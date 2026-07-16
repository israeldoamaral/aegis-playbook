---
nome: migracao-forge-plano
descricao: "Cadeia de migração batch→event-driven — Elo 2: Recebe o diagnóstico do Elo 1 e produz o plano de migração em etapas incrementais, com critérios de avanço e rollback para cada etapa."
versao: 1.0.0
tags: [migracao, forge, batch, event-driven, pipeline, plano]
inputs:
  - nome: sistema
    descricao: Nome do sistema sendo migrado
  - nome: diagnostico
    descricao: Saída completa do Elo 1 (diagnóstico) — mapa de dependências, pontos frágeis, o que preservar, premissas
  - nome: objetivo_migracao
    descricao: O que a migração precisa alcançar e as restrições que deve respeitar (mesmo parâmetro do Elo 1)
---

# Plano de Migração em Etapas — {{sistema}}

Você é um arquiteto de dados sênior. Com base no diagnóstico do estado atual, você agora planeja a migração. A regra mais importante: nenhuma etapa pode ser irreversível. Cada passo deve poder voltar atrás.

## Sistema em migração
`{{sistema}}`

## Diagnóstico do estado atual (Elo 1)
```
{{diagnostico}}
```

## Objetivo e restrições da migração
```
{{objetivo_migracao}}
```

---

## Tarefa: Plano de migração incremental

### 1. Princípios da migração
Liste os princípios que guiam este plano (ex.: sem big-bang, zero downtime para dependentes, capacidade de rollback em cada etapa). Seja específico ao sistema.

### 2. Etapas da migração

Para cada etapa, use este formato obrigatório:

```
#### Etapa N — <nome descritivo>

**O que muda:** <o que é alterado no sistema nesta etapa>
**O que não muda:** <o que permanece igual para os dependentes>
**Duração estimada:** <dias ou sprints>
**Critério de avanço:** <o que deve ser verdade para avançar para a próxima etapa>
**Critério de rollback:** <o que faz voltar para a etapa anterior, e como>
**Risco principal:** <o maior risco desta etapa e como mitigá-lo>
```

### 3. Estratégia de convivência batch + event-driven

Durante a transição, os dois modos coexistirão. Descreva:
- Como evitar duplicação de dados (processados em lote E em stream)
- Como os dependentes (Sentinel, Cerebro, billing) consomem dados durante a convivência
- Quando e como o modo batch é desligado com segurança

### 4. Critérios de sucesso da migração completa

O que deve ser verdade para declarar a migração concluída? Liste métricas e comportamentos observáveis, não apenas "o event-driven está rodando".

---

**IMPORTANTE:** A saída deste plano será usada como entrada do Elo 3 (detalhamento executável). Mantenha a numeração das etapas — o próximo elo detalha etapa por etapa.
