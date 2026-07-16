---
nome: backpressure-relay
descricao: Recebe o estado atual de um barramento de eventos e as restrições do negócio, compara múltiplas estratégias de backpressure com prós e contras explícitos, e recomenda a mais adequada com justificativa baseada nas restrições.
versao: 1.0.0
tags: [backpressure, relay, mensageria, decisao-tecnica, sre, arquitetura]
inputs:
  - nome: estado_atual
    descricao: Capacidade, throughput observado, retenção e consumidores do barramento de eventos
  - nome: restricoes
    descricao: SLAs, restrições orçamentárias e requisitos não-funcionais que a solução deve respeitar
  - nome: candidatos
    descricao: Lista das estratégias de backpressure que estão em cima da mesa para avaliação (pode ser omitido — o modelo sugerirá candidatos)
---

# backpressure-relay

## Objetivo

Apoia decisões de arquitetura em sistemas de mensageria/eventos quando a capacidade de processamento é excedida. Em vez de solicitar uma resposta única à IA, o prompt força uma análise comparativa estruturada: cada candidato é avaliado contra as restrições reais do negócio antes de qualquer recomendação.

## Decisão de método

O prompt usa **análise multi-perspectiva com restrições explícitas**: os candidatos são avaliados individualmente contra cada restrição antes da recomendação, e o Passo 4 exige que o modelo especifique as condições que mudariam a decisão.

Essa estrutura evita o anti-padrão mais comum com IA em decisões de arquitetura: o modelo recomenda uma solução "best practice" genérica sem considerar as restrições específicas do cenário (orçamento, SLAs diferentes por consumidor, histórico de perda de dados).

## Casos de uso

- Incidente de pico de ingestão: decidir como proteger consumidores críticos
- Planejamento de capacidade: escolher estratégia antes que o pico aconteça
- Revisão de arquitetura: avaliar se a estratégia atual ainda é adequada dado novo volume

## Como usar

1. Preencha `{{estado_atual}}` com throughput sustentado, pico observado, retenção e lista de consumidores
2. Preencha `{{restricoes}}` com SLAs por consumidor, restrições de orçamento, requisitos de não-perda
3. Preencha `{{candidatos}}` com as estratégias que o time já discutiu (opcional — o modelo propõe se omitido)
4. Execute o prompt e use a saída como insumo para a decisão — não como substituto dela

## Limitações

- O prompt apoia a decisão, não a toma. A recomendação do modelo deve ser validada por quem conhece o histórico do sistema e as restrições não documentadas.
- Estratégias de backpressure têm implicações de implementação que o modelo não pode estimar com precisão (complexidade de migração, débito técnico existente).
- O Passo 4 (condições de revisão) é o mais valioso para planejamento futuro — não ignore.

## Modelo recomendado

Claude Sonnet 4 ou GPT-4o. Decisões arquiteturais exigem raciocínio contextual — o modelo precisa entender que "prós e contras" genéricos não servem; precisa avaliá-los contra as restrições específicas fornecidas.

## Histórico de versões

| Versão | Data       | Descrição                          |
|--------|------------|------------------------------------|
| 1.0.0  | 2026-05-13 | Versão inicial do playbook Aegis   |
