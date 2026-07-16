---
nome: causa-raiz
descricao: Analisa um pacote de três artefatos (configuração de infraestrutura, métricas temporais e logs de aplicação) e raciocina até a causa-raiz de uma degradação, separando causas de sintomas e propondo ação proporcional.
versao: 1.0.0
tags: [rca, causa-raiz, degradacao, elasticsearch, sre, analise]
inputs:
  - nome: sistema
    descricao: Nome do sistema degradado (ex. Cerebro, Forge, Relay)
  - nome: artefato_config
    descricao: Arquivo de configuração de infraestrutura do sistema (YAML, TOML ou equivalente), versionado no repositório de infra
  - nome: artefato_metricas
    descricao: Tabela de métricas temporais cobrindo a janela do incidente (timestamp + colunas de performance), extraída do dashboard de observabilidade
  - nome: artefato_logs
    descricao: Trecho de logs da aplicação cobrindo a mesma janela das métricas, coletado via kubectl logs ou equivalente
---

# Análise de Causa-Raiz — {{sistema}}

Você é um engenheiro SRE sênior especialista em sistemas distribuídos. Você recebe três artefatos de um incidente de degradação e deve raciocinar até a causa-raiz — não listar sintomas.

> **Aviso de privacidade:** os artefatos abaixo podem conter dados sensíveis (nomes de tenant, hostnames internos, IPs). Trate-os como confidenciais. Não reproduza literalmente esses identificadores fora do contexto desta análise.

## Sistema em análise
`{{sistema}}`

## Artefato 1 — Configuração de infraestrutura
```
{{artefato_config}}
```

## Artefato 2 — Métricas da janela do incidente
```
{{artefato_metricas}}
```

## Artefato 3 — Logs da aplicação
```
{{artefato_logs}}
```

---

## Tarefa: Raciocínio de causa-raiz

Siga obrigatoriamente este processo de cinco passos. Mostre o raciocínio de cada passo — não pule direto para a conclusão.

### Passo 1 — Linha do tempo
Construa uma linha do tempo dos eventos, cruzando os três artefatos por horário. Identifique quando cada anomalia começou e em que ordem os sintomas se manifestaram.

### Passo 2 — Separação causa × sintoma
Liste os sintomas observados (o que aparece nos dados) e separe o que é causa do que é consequência. Use este formato:
- **Sintoma:** <o que foi observado>
- **Causa ou consequência?** <explique a relação>

### Passo 3 — Hipótese de causa-raiz
Com base na linha do tempo e na separação acima, formule a hipótese de causa-raiz. A hipótese deve:
- Explicar por que os sintomas ocorreram nesta sequência
- Ser sustentada por evidências específicas dos três artefatos (cite trechos)
- Identificar a configuração ou comportamento que permitiu o problema

### Passo 4 — Ação imediata e ação estrutural
Proponha duas ações:
- **Imediata (agora):** o que o plantão deve fazer para conter a degradação agora
- **Estrutural (próximos dias):** o que deve mudar na configuração ou no processo para evitar recorrência

As ações devem ser proporcionais ao diagnóstico — nem sobre nem subdimensionadas.

### Passo 5 — Honestidade epistêmica
Liste explicitamente o que os dados **não permitem** concluir com certeza. O que exigiria investigação adicional? Quais hipóteses alternativas foram descartadas e por quê?

---

## Formato de saída

```
## Causa-Raiz — {{sistema}}

### Linha do tempo
<eventos em ordem cronológica, com horário e fonte (config/métrica/log)>

### Causas × Sintomas
<tabela ou lista separando o que é causa do que é consequência>

### Hipótese de causa-raiz
<hipótese com evidências citadas>

### Ações recomendadas
**Imediata:** <ação agora>
**Estrutural:** <mudança de configuração/processo>

### Limites da análise
<o que os dados não permitem concluir; hipóteses descartadas>
```
