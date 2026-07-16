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

# Decisão de Estratégia de Backpressure — Barramento de Eventos

Você é um arquiteto de sistemas distribuídos sênior com experiência em plataformas de telemetria de alta escala. Uma decisão de arquitetura precisa ser tomada e você deve apoiá-la com análise comparativa rigorosa — não com uma recomendação isolada.

## Estado atual do barramento

```
{{estado_atual}}
```

## Restrições que a solução deve respeitar

```
{{restricoes}}
```

## Estratégias candidatas a avaliar

```
{{candidatos}}
```

*(Se a lista acima estiver vazia, proponha os 3 a 5 candidatos mais relevantes para o cenário antes de avaliá-los.)*

---

## Tarefa: Análise comparativa e recomendação

### Passo 1 — Entendimento do problema

Caracterize o problema em duas frases:
- **O que está acontecendo:** qual é o gap entre capacidade e demanda observada
- **O que está em risco:** quais SLAs e requisitos são ameaçados se nada for feito

### Passo 2 — Avaliação de cada candidato

Para cada estratégia candidata, preencha obrigatoriamente:

```
### <Nome da estratégia>
**O que faz:** <descrição em 1-2 frases, sem jargão desnecessário>
**Respeita os SLAs?** <sim/não/parcialmente — explique>
**Prós:**
  - <prós relevantes para ESTE cenário específico, não prós genéricos>
**Contras:**
  - <contras relevantes para ESTE cenário, incluindo custo, complexidade, risco>
**Encaixe com as restrições:** <avaliação explícita contra cada restrição listada>
```

### Passo 3 — Recomendação

Após comparar todos os candidatos:
1. Indique qual estratégia (ou combinação) você recomenda
2. Explique por que ela é superior às demais **para este cenário específico** — não em geral
3. Aponte o principal risco da recomendação e como mitigá-lo
4. Indique qual candidato ficou em segundo lugar e por que foi preterido

### Passo 4 — Condições de revisão

Liste as condições que fariam você reconsiderar a recomendação. Por exemplo:
- "Se o orçamento aumentar em X%, o candidato Y passa a ser preferível porque..."
- "Se o SLA de alerting mudar para Z segundos, a estratégia W se torna mais atrativa..."

---

## Restrições de formato

- Cada "prós" e "contras" deve ter ao menos 2 itens específicos ao cenário
- Não use linguagem vaga como "pode ser eficiente" ou "depende do caso" sem especificar as condições
- A recomendação deve ser uma decisão, não um "depende" sem resolução
- Máximo de 600 palavras para a seção de recomendação (Passos 3 e 4)
