---
nome: nota-de-triagem
descricao: Transforma um alerta cru do Sentinel em nota de triagem padronizada de cinco campos (ALERTA, IMPACTO, HIPÓTESE INICIAL, AÇÃO IMEDIATA, ESCALAR PARA), pronta para o handoff de turno.
versao: 1.0.0
tags: [alerting, triagem, padrao, handoff, sentinel]
inputs:
  - nome: alerta_cru
    descricao: Texto bruto do alerta disparado pelo Sentinel, incluindo timestamp, sistema de origem, métricas e contexto disponível
---

# nota-de-triagem

## Objetivo

Padroniza a nota de triagem que o plantonista registra a cada alerta do Sentinel, eliminando variações de formato entre turnos. Qualquer engenheiro que assume o turno lê a mesma estrutura e sabe imediatamente o que está acontecendo, qual o impacto, o que já foi feito e quando escalar.

## Decisão de método

O prompt usa **few-shot implícito via restrições de formato**: em vez de colar os três exemplos de nota pronta como few-shot no corpo do prompt, as regras de preenchimento campo a campo ensinam o padrão de forma mais robusta e resistente a overfitting no estilo dos exemplos. O modelo aprende a estrutura lógica (o que vai em cada campo e por quê), não apenas a imitar o formato superficial.

Os três exemplos de referência do time foram usados durante o meta-prompting para extrair as regras implícitas de preenchimento e validar que o prompt as reproduz fielmente.

## Casos de uso

- Alerta dispara no plantão → plantonista cola o alerta cru e gera nota em segundos
- Handoff de turno: gerar nota retroativa de alertas do turno anterior que não foram documentados
- Treinamento de novos membros do time: o prompt serve de modelo do padrão esperado

## Como usar

1. Copie o texto completo do alerta do Sentinel (com timestamp, sistema, métricas)
2. Cole no parâmetro `{{alerta_cru}}`
3. Execute o prompt
4. Revise a HIPÓTESE INICIAL — o modelo usa o contexto do alerta, mas a confirmação é humana

## Exemplo de entrada

```
alerta_cru:
2026-05-13 03:11:00 UTC [Relay] ingest reject rate 6% for 8min,
tenant wakanda-systems, buffer saturated after deploy 02:55
```

## Exemplo de saída esperada

```
ALERTA: Relay - taxa de rejeição de ingestão em 6% por 8min
IMPACTO: ingestão de telemetry do tenant wakanda-systems interrompida parcialmente
HIPÓTESE INICIAL: deploy do Relay às 02:55 saturou o buffer de ingestão
AÇÃO IMEDIATA: avaliar rollback do deploy 02:55 e monitorar taxa de rejeição
ESCALAR PARA: @relay-core se a rejeição não cair em 10min
```

## Limitações

- A HIPÓTESE INICIAL depende do contexto do alerta — se o alerta não contiver pistas (deploy recente, tenant específico), o modelo escreverá "hipótese a confirmar". Isso é comportamento correto: o prompt não fabrica causas.
- O campo ESCALAR PARA usa o handle `@nome-do-time` — se o alerta não indicar o time responsável, o modelo usará um handle genérico baseado no sistema afetado. Revise antes de publicar.
- **Dados sensíveis:** nomes de tenant (ex.: wakanda-systems, stark-industries) são dados de cliente e devem ser avaliados antes de enviar a modelos externos. Use `<tenant-id>` se a política de privacidade exigir.

## Modelo recomendado

GPT-4o-mini ou Claude Haiku. A tarefa é de extração e reformatação estruturada — não exige raciocínio complexo. Modelos menores e mais rápidos são preferíveis para garantir latência baixa no plantão.

## Histórico de versões

| Versão | Data       | Descrição                          |
|--------|------------|------------------------------------|
| 1.0.0  | 2026-05-13 | Versão inicial do playbook Aegis   |
