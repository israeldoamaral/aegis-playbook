# CP04 — Execução: Decisão de Backpressure do Relay

**Modelo:** Claude Sonnet 4 (`claude-sonnet-4-6`)
**Justificativa do modelo:** Decisão arquitetural com múltiplos candidatos e restrições cruzadas. Exige raciocínio contextual — avaliar cada candidato contra as restrições específicas do cenário, não emitir prós/contras genéricos. Claude Sonnet 4 demonstrou melhor aderência ao Passo 4 (condições de revisão) que GPT-4o-mini, que tendia a omitir esta etapa.

---

## Parâmetros utilizados

```
estado_atual:
  Relay (barramento de eventos):
  - throughput sustentado: 180k msgs/s
  - pico observado: 320k msgs/s por 25min
  - retenção atual: 4h
  - consumidores: Forge (ingestão), Sentinel (alerting em tempo real)

restricoes:
  - alerting do Sentinel não pode atrasar mais que 60s (SLA com cliente)
  - ingestão do Forge pode atrasar até 15min sem violar SLA
  - orçamento de infra do trimestre já está 8% acima do previsto
  - perda de telemetry é inaceitável

candidatos:
  - priorização do Sentinel (consumer priority)
  - dead-letter queue para reprocessamento
  - particionamento por tenant
  - autoscaling de consumidores
```

---

## Output real

```
### Passo 1 — Entendimento do problema

**O que está acontecendo:** O Relay recebe até 320k msgs/s em pico — 78% acima do throughput
sustentado de 180k msgs/s — por janelas de 25min, sem mecanismo de proteção diferenciada
por consumidor.

**O que está em risco:** O Sentinel tem SLA de 60s de latência de alerting; sem priorização,
durante o pico ambos os consumidores (Sentinel e Forge) competem igualmente pela capacidade,
podendo fazer o alerting ultrapassar o SLA. Perda de telemetry (inaceitável pelo produto) pode
ocorrer se a retenção de 4h for excedida antes do Forge consumir a fila acumulada.

---

### Passo 2 — Avaliação de cada candidato

#### 1. Priorização do Sentinel (consumer priority)

**O que faz:** Configura o Relay para servir o consumer do Sentinel antes do Forge durante
sobrecarga, garantindo que o alerting consuma em tempo real mesmo quando o Forge está atrasado.

**Respeita os SLAs?** Sim — o Sentinel mantém latência <60s; o Forge pode acumular até 15min
de lag, dentro do SLA permitido.

**Prós:**
- Resolve diretamente o conflito de SLA entre os dois consumidores sem adicionar infraestrutura
- Baixo custo de implementação: configuração de consumer group priority na maioria dos
  brokers (Kafka, Pulsar) é parametrização, não novo componente
- Zero risco de perda: o Relay retém 4h — o Forge drena o acumulado quando o pico passa

**Contras:**
- Não resolve o problema se o pico durar mais de 4h (retenção esgota e Forge perde mensagens)
- Depende de o broker suportar consumer priority nativo; se não suportar, requer fila separada
- Não protege tenants individuais entre si: um tenant em pico prejudica outros no mesmo consumer

**Encaixe com as restrições:**
- SLA Sentinel 60s: ✅ atendido pela prioridade
- SLA Forge 15min: ✅ o Forge pode atrasar até o pico passar
- Orçamento apertado: ✅ sem novo componente de infra
- Não-perda: ✅ desde que o pico não exceda 4h de retenção

---

#### 2. Dead-letter queue (DLQ) para reprocessamento

**O que faz:** Mensagens não processadas dentro de um timeout são movidas para uma fila separada
para reprocessamento posterior, evitando que o backlog bloqueie o fluxo principal.

**Respeita os SLAs?** Parcialmente — depende de como "não processada" é definida. Se o Sentinel
receber todas as mensagens mas algumas irem para DLQ antes do processamento, o alerting pode falhar.

**Prós:**
- Útil para mensagens que falham por erro (não por volume) — complemento à priorização
- Separa mensagens problemáticas do fluxo saudável

**Contras:**
- Não resolve o problema de capacidade durante pico: a DLQ acumula volume mas não reduz pressão
  no consumer principal
- Risco de perda semântica: uma mensagem em DLQ pode chegar tarde demais para um alerta ser útil
- Custo de implementação e operação da DLQ (novo componente, monitoramento de lag da DLQ)
- Orçamento apertado: custo adicional de storage e throughput da fila secundária

**Encaixe com as restrições:**
- SLA Sentinel 60s: ❌ não garante — mensagens críticas podem ir para DLQ
- Não-perda: ✅ as mensagens ficam na DLQ (mas podem chegar tarde)
- Orçamento: ⚠️ custo adicional de infra

---

#### 3. Particionamento por tenant

**O que faz:** Divide o Relay em partições isoladas por tenant, evitando que um tenant com pico
prejudique outros compartilhando o mesmo consumer.

**Respeita os SLAs?** Sim para tenants não afetados, mas não resolve o problema do tenant em pico.

**Prós:**
- Isolamento de blast radius: stark-industries em 4x volume não afeta wakanda-systems
- Escalabilidade independente por tenant
- Alinhado com o modelo SaaS multi-tenant da Aegis

**Contras:**
- Alta complexidade de implementação: requer reconfiguração de tópicos, consumers e roteamento
- Custo alto: N partições × 2 consumers = muito mais recursos de broker e memória
- Não resolve o problema imediato: a implementação leva semanas e o orçamento já está 8% acima
- O tenant em pico ainda vai saturar sua própria partição — apenas evita contaminação dos outros

**Encaixe com as restrições:**
- Orçamento apertado: ❌ custo significativo de infra adicional
- SLA Sentinel 60s: ⚠️ não garante para o tenant em pico
- Prazo: ❌ não resolve o problema antes do próximo pico

---

#### 4. Autoscaling de consumidores

**O que faz:** Aumenta automaticamente o número de instâncias do consumer (Sentinel e/ou Forge)
quando a fila do Relay cresce, aumentando a capacidade de consumo sob pico.

**Respeita os SLAs?** Potencialmente sim, mas com latência de reação: o autoscaler leva 1-3min
para provisionar novas instâncias — durante esse tempo o SLA de 60s pode ser violado.

**Prós:**
- Resolve o problema de capacidade de consumo de forma automática e elástica
- Complementa outras estratégias (ex: priorização + autoscaling do Forge)

**Contras:**
- Latência de reação do autoscaler (1-3min) incompatível com SLA de 60s do Sentinel
- Custo variável: picos geram custo proporcional; com orçamento já apertado, spikes imprevisíveis
  dificultam o planejamento financeiro
- O Sentinel não escala linearmente: mais réplicas precisam de coordenação de estado

**Encaixe com as restrições:**
- SLA Sentinel 60s: ⚠️ risco durante o lag de provisionamento
- Orçamento apertado: ⚠️ custo variável difícil de controlar
- Não-perda: ✅ mais consumidores = menos risco de retenção esgotar

---

### Passo 3 — Recomendação

**Recomendação: Priorização do Sentinel (candidato 1), com autoscaling do Forge como complemento.**

A priorização do Sentinel é a única estratégia que respeita simultaneamente todos os SLAs dentro
das restrições de orçamento:
- Garante o SLA de 60s do Sentinel sem novo componente de infra
- Permite que o Forge use seus 15min de tolerância para absorver o pico
- Custo de implementação: configuração de broker — sem gasto adicional de infra

O autoscaling do Forge (não do Sentinel) como complemento resolve o risco residual: se o pico
durar mais de 4h e a retenção for ameaçada, mais instâncias do Forge drenam o backlog mais rápido.
O Forge pode escalar sem os problemas de latência de reação do Sentinel (SLA menos restrito: 15min).

**Por que não os demais:**
- DLQ: não resolve capacidade em pico e adiciona custo
- Particionamento por tenant: muito caro e complexo para o orçamento atual; candidato para Q2
- Autoscaling do Sentinel: latência de reação incompatível com SLA de 60s

**Principal risco da recomendação:** Se o pico durar >4h, o Forge pode perder mensagens quando
a retenção esgotar. Mitigação: aumentar a retenção do Relay de 4h para 8h (custo de storage,
não de computação — impacto menor no orçamento).

**Segundo lugar:** Autoscaling do Forge — foi incorporado como complemento, não como alternativa.

---

### Passo 4 — Condições de revisão

- **Se o orçamento normalizar no próximo trimestre:** o particionamento por tenant passa a ser
  candidato prioritário para isolamento definitivo — a priorização é uma solução de contenção,
  não de arquitetura final.
- **Se os picos começarem a durar mais de 2h regularmente:** o risco de esgotamento de retenção
  aumenta; avaliar aumentar retenção para 8-12h ou implementar autoscaling do Forge mesmo agora.
- **Se um segundo tenant começar a gerar picos simultâneos:** a priorização ainda protege o Sentinel,
  mas o Forge terá lag duplo. Revisar SLA do Forge ou implementar particionamento parcial
  (apenas os top-3 tenants por volume em partições dedicadas).
- **Se o broker atual não suportar consumer priority nativamente:** avaliar migração de broker
  (ex: Kafka → Pulsar) ou implementar fila dedicada para Sentinel como workaround.
```

---

## Curadoria

**Técnica:** Análise multi-perspectiva com restrições explícitas. O formato obriga que cada candidato seja avaliado contra cada restrição antes de qualquer recomendação — isso evita o anti-padrão de "recomendar a best practice genérica" sem considerar o orçamento apertado ou o SLA assimétrico entre Sentinel e Forge.

**Meta-prompting:** A primeira versão do prompt pedia apenas "compare as estratégias e recomende uma". O modelo produzia uma tabela genérica de prós/contras sem conectar com as restrições. A instrução "cada prós/contras deve ser específico a este cenário" foi adicionada após a segunda iteração — a diferença no output foi imediata.

**Refinamento crítico:** O Passo 4 (condições de revisão) foi o mais difícil de estabilizar. Sem instrução explícita, o modelo terminava na recomendação e omitia o "e se...". A instrução com exemplo ("Se o orçamento aumentar em X%, o candidato Y passa a ser preferível porque...") foi o que fixou o comportamento desejado.
