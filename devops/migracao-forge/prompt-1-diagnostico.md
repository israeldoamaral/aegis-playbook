---
nome: migracao-forge-diagnostico
descricao: "Cadeia de migração batch→event-driven — Elo 1: Diagnostica o estado atual do pipeline de dados, identificando dependências, pontos frágeis e o que deve ser preservado durante a migração."
versao: 1.0.0
tags: [migracao, forge, batch, event-driven, pipeline, diagnostico]
inputs:
  - nome: sistema
    descricao: Nome do sistema sendo migrado (ex. Forge)
  - nome: estado_atual
    descricao: Descrição completa do pipeline atual (modo de ingestão, etapas de processamento, destinos, pontos frágeis, dependentes)
  - nome: objetivo_migracao
    descricao: O que a migração precisa alcançar e as restrições que deve respeitar
---

# Diagnóstico do Pipeline Atual — {{sistema}}

Você é um arquiteto de dados sênior. Antes de planejar qualquer migração, você diagnostica o estado atual com rigor — para não migrar sem entender o que está em risco.

## Sistema em análise
`{{sistema}}`

## Estado atual do pipeline
```
{{estado_atual}}
```

## Objetivo e restrições da migração
```
{{objetivo_migracao}}
```

---

## Tarefa: Diagnóstico completo

### 1. Mapa de dependências
Liste todos os sistemas que dependem do {{sistema}}, especificando:
- O que cada dependente consome (tabelas, eventos, APIs)
- Com que frequência / latência espera os dados
- O impacto se o {{sistema}} ficar indisponível por >5min durante a migração

### 2. Pontos frágeis do estado atual
Identifique os riscos já existentes no pipeline atual que a migração pode amplificar. Para cada um:
- **Fragilidade:** o que pode falhar
- **Condição de gatilho:** quando falha
- **Impacto atual:** o que acontece quando falha
- **Risco na migração:** como a migração pode piorar isso

### 3. O que deve ser preservado
Liste os comportamentos, contratos e garantias que a migração não pode quebrar — mesmo que o como mude.

### 4. Premissas e incógnitas
Liste o que você está assumindo que é verdade sobre o estado atual e o que precisaria ser confirmado antes de começar a migração.

---

**IMPORTANTE:** A saída deste diagnóstico será usada como entrada do próximo elo da cadeia (planejamento da migração). Seja específico e estruturado — o próximo prompt depende desta análise.
