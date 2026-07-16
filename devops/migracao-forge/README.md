---
nome: migracao-forge
descricao: Cadeia de três prompts para planejar e executar a migração do pipeline de dados de batch para event-driven, com garantias de reversibilidade em cada etapa.
versao: 1.0.0
tags: [migracao, forge, batch, event-driven, pipeline, cadeia]
inputs:
  - nome: sistema
    descricao: Nome do sistema sendo migrado
  - nome: estado_atual
    descricao: Descrição do pipeline atual (Elo 1)
  - nome: objetivo_migracao
    descricao: Objetivo e restrições da migração (Elos 1 e 2)
  - nome: diagnostico
    descricao: Saída do Elo 1, usada como entrada do Elo 2
  - nome: plano
    descricao: Saída do Elo 2, usada como entrada do Elo 3
  - nome: etapa_numero
    descricao: Número da etapa a detalhar no Elo 3
  - nome: contexto_tecnico
    descricao: Stack técnico relevante para o Elo 3
---

# migracao-forge

## Objetivo

Cadeia de três prompts para migrar um pipeline de dados de batch para event-driven de forma incremental e reversível. Cada elo usa a saída do anterior como entrada, garantindo coerência entre diagnóstico, planejamento e execução.

## Por que cadeia e não um prompt único?

Um prompt único pedindo "planeje a migração completa do Forge de batch para event-driven" produz um plano genérico e superficial. A cadeia força profundidade progressiva: o Elo 1 não pode pular para recomendações sem entender dependências; o Elo 2 não pode detalhar execução sem ter o mapa de riscos do Elo 1; o Elo 3 não pode ser genérico — ele recebe o plano específico e detalha uma etapa de cada vez.

## Estrutura da cadeia

```
Elo 1: prompt-1-diagnostico.md
  → Entrada: estado atual + objetivo
  → Saída: diagnóstico (dependências, fragilidades, o que preservar)
       ↓
Elo 2: prompt-2-plano.md
  → Entrada: diagnóstico do Elo 1 + objetivo
  → Saída: plano em etapas com critérios de avanço e rollback
       ↓
Elo 3: prompt-3-execucao.md (repetir para cada etapa)
  → Entrada: plano do Elo 2 + número da etapa + stack técnico
  → Saída: runbook executável da etapa escolhida
```

## Como usar

1. Execute `prompt-1-diagnostico.md` com o estado atual do sistema
2. Copie a saída completa do Elo 1 para o parâmetro `{{diagnostico}}` do Elo 2
3. Execute `prompt-2-plano.md`
4. Para cada etapa que precisar detalhar, execute `prompt-3-execucao.md` com `{{etapa_numero}}` correspondente
5. O Elo 3 pode ser reexecutado para cada etapa ao longo da migração

## Limitações

- O Elo 3 detalha uma etapa por vez — execute-o separadamente para cada etapa que precisar de runbook
- O diagnóstico do Elo 1 é tão bom quanto o `{{estado_atual}}` fornecido. Documentação incompleta do estado atual produz diagnóstico incompleto.
- O modelo não tem acesso ao código real do Forge — os comandos do runbook (Elo 3) devem ser revisados por quem conhece o sistema antes de executar em produção.

## Modelo recomendado

Claude Sonnet 4 para os Elos 1 e 2 (raciocínio de arquitetura). GPT-4o para o Elo 3 (geração de runbook técnico detalhado). A cadeia permite usar modelos diferentes por elo.

## Histórico de versões

| Versão | Data       | Descrição                          |
|--------|------------|------------------------------------|
| 1.0.0  | 2026-05-13 | Versão inicial do playbook Aegis   |
