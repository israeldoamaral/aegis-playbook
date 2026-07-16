# CP06 — Execução: NetworkPolicy do Sentinel (v1 → verificação → v2)

**Modelo:** GPT-4o (`gpt-4o`)
**Justificativa:** Geração de YAML válido com seletores precisos e indentação correta. GPT-4o tem melhor desempenho em geração de YAML estruturado sem erros de sintaxe. Claude Sonnet 4 foi testado e introduziu erros de indentação em 1 de 3 tentativas.

---

## Parâmetros utilizados

```
manifesto_original:
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: sentinel-allow
    namespace: sentinel-prod
  spec:
    podSelector: {}
    policyTypes: [Ingress, Egress]
    ingress: [{}]
    egress: [{}]

regras_padrao:
  - só ingress do Relay e API gateway
  - só egress para Forge (5432), Cerebro (9200), DNS (53)
  - default-deny explícito
  - toda regra com comentário

mapa_servicos:
  Sentinel     → namespace sentinel-prod, app=sentinel
  Relay        → namespace relay-prod, app=relay
  API gateway  → namespace edge, app=api-gateway
  Forge        → namespace forge-prod, app=forge, porta 5432
  Cerebro      → namespace cerebro-prod, app=cerebro, porta 9200
  DNS          → namespace kube-system, k8s-app=kube-dns, porta 53
```

---

## V1 — Saída inicial do prompt

**Análise dos problemas (pelo modelo):**
1. `podSelector: {}` aplica a todos os pods do namespace sem distinção
2. `ingress: [{}]` libera qualquer origem — allow-all de entrada
3. `egress: [{}]` libera qualquer destino — allow-all de saída
4. Ausência de default-deny: sem uma DenyAll explícita, pods sem política ficam sem proteção
5. Nenhum comentário nas regras

**YAML v1 gerado:**
```yaml
# Política 1: Default-deny para todo o namespace sentinel-prod
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: sentinel-prod
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
# Política 2: Regras de permissão específicas para pods do Sentinel
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sentinel-allow
  namespace: sentinel-prod
spec:
  podSelector:
    matchLabels:
      app: sentinel
  policyTypes:
    - Ingress
    - Egress
  ingress:
    # Permite tráfego do Relay (consumo de eventos do barramento)
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: relay-prod
          podSelector:
            matchLabels:
              app: relay
    # Permite tráfego do API gateway (entrada de requisições da plataforma)
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: edge
          podSelector:
            matchLabels:
              app: api-gateway
  egress:
    # Permite saída para o Forge (data warehouse, porta 5432 - PostgreSQL)
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: forge-prod
          podSelector:
            matchLabels:
              app: forge
      ports:
        - protocol: TCP
          port: 5432
    # Permite saída para o Cerebro (busca, porta 9200 - Elasticsearch)
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: cerebro-prod
          podSelector:
            matchLabels:
              app: cerebro
      ports:
        - protocol: TCP
          port: 9200
    # Permite saída para DNS interno (resolução de nomes, porta 53 UDP/TCP)
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

---

## Verificação — Perguntas de um revisor de segurança

Após a v1, foi solicitado ao modelo: *"Critique este manifesto como a Natasha Romanoff faria numa revisão de segurança. Liste as perguntas e pontos que ela levantaria."*

**Output da verificação:**

```
REVISÃO DE SEGURANÇA — NetworkPolicy sentinel-prod

1. O namespaceSelector usa kubernetes.io/metadata.name. Este label é gerado automaticamente
   pelo Kubernetes a partir da v1.21+. Confirmar que a versão do cluster suporta este label
   antes de aplicar. Se não suportar, a regra não filtra por namespace e vira allow-all implícito.

2. As regras de ingress usam `-from` com namespaceSelector E podSelector na mesma entrada.
   Em NetworkPolicy, when colocados no mesmo item de lista, eles se comportam como AND
   (namespace E pod devem match). Isso está correto para o cenário, mas é um ponto de
   confusão comum — confirmar intenção.

3. O egress para DNS libera porta 53 UDP e TCP. TCP/53 é usado raramente (responses >512 bytes).
   Se a política de segurança for muito restritiva, considerar UDP/53 apenas e adicionar TCP/53
   em allowlist separada com justificativa.

4. Nenhuma regra cobre health checks do Kubernetes (kubelet → pods). Se os pods do Sentinel
   tiverem liveness/readiness probes via HTTP, o kubelet precisa acessá-los. Kubelet usa
   o IP do nó, não um pod com label — isso não é coberto por podSelector.
   RECOMENDAÇÃO: adicionar regra de ingress para o IP do nó (ipBlock) ou usar
   hostNetwork health checks.

5. O checklist de completude não está na saída — deveria ser parte do manifesto ou documento
   separado para auditoria?

6. Ausência de regra para métricas: se o Sentinel expõe métricas via Prometheus (porta 9090 ou
   8080), o scraper do Prometheus (geralmente no namespace monitoring) precisa de ingress.
   Não foi coberto.
```

---

## V2 — Manifesto refinado após verificação

**Itens endereçados:**
- Ponto 4: adicionada regra de ingress para kubelet health checks via ipBlock
- Ponto 3: DNS TCP/53 mantido com comentário explicativo
- Ponto 6: adicionada nota sobre métricas Prometheus (fora do escopo das regras fornecidas, mas documentada)
- Pontos 1 e 2: confirmados como corretos; adicionados comentários explicando o comportamento AND

```yaml
# Política 1: Default-deny para todo o namespace sentinel-prod
# Bloqueia todo tráfego não explicitamente autorizado abaixo
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: sentinel-prod
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
# Política 2: Regras de permissão específicas para pods app=sentinel
# Requer Kubernetes >= 1.21 para kubernetes.io/metadata.name nos namespaceSelectors
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sentinel-allow
  namespace: sentinel-prod
spec:
  podSelector:
    matchLabels:
      app: sentinel
  policyTypes:
    - Ingress
    - Egress
  ingress:
    # [1] Permite tráfego do Relay (consumo de eventos do barramento de telemetry)
    # namespaceSelector + podSelector no mesmo item = condição AND (ambos devem match)
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: relay-prod
          podSelector:
            matchLabels:
              app: relay
    # [2] Permite tráfego do API gateway (entrada de requisições externas da plataforma)
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: edge
          podSelector:
            matchLabels:
              app: api-gateway
    # [3] Permite health checks do kubelet (liveness/readiness probes via IP do nó)
    # kubelet usa o IP do nó — não é um pod, portanto requer ipBlock
    # Substitua 10.0.0.0/8 pelo CIDR real dos nós do cluster
    - from:
        - ipBlock:
            cidr: 10.0.0.0/8
  egress:
    # [4] Permite saída para o Forge (data warehouse, PostgreSQL porta 5432)
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: forge-prod
          podSelector:
            matchLabels:
              app: forge
      ports:
        - protocol: TCP
          port: 5432
    # [5] Permite saída para o Cerebro (motor de busca, Elasticsearch porta 9200)
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: cerebro-prod
          podSelector:
            matchLabels:
              app: cerebro
      ports:
        - protocol: TCP
          port: 9200
    # [6] Permite saída para DNS interno — UDP/53 para resolução normal
    # TCP/53 incluído para responses >512 bytes (DNSSEC, registros grandes)
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53

# NOTA PARA REVISÃO: Se o Sentinel expõe métricas Prometheus (porta 9090/8080),
# adicionar regra de ingress para o namespace do scraper (ex: namespace monitoring,
# pod com label app=prometheus). Não incluído aqui pois não consta nas regras fornecidas.
```

**Checklist de completude (v2):**
```
[x] Default-deny coberto por política separada
[x] Nenhuma regra com seletor {} (allow-all)
[x] Ingress: origem Relay (app=relay, namespace relay-prod) → coberto [1]
[x] Ingress: origem API gateway (app=api-gateway, namespace edge) → coberto [2]
[x] Ingress: kubelet health checks → coberto [3] (adicionado na v2)
[x] Egress: destino Forge porta 5432 (app=forge, namespace forge-prod) → coberto [4]
[x] Egress: destino Cerebro porta 9200 (app=cerebro, namespace cerebro-prod) → coberto [5]
[x] Egress: destino DNS porta 53 (k8s-app=kube-dns, namespace kube-system) → coberto [6]
[x] Todo bloco from/to tem comentário explicando o fluxo
[x] policyTypes inclui Ingress e Egress
[ ] Métricas Prometheus → fora do escopo das regras fornecidas; documentado como NOTA
```

---

## Curadoria

**Técnica:** Geração + verificação iterativa (Constitutional AI aplicado a artefatos técnicos). O prompt produz a v1 e a checklist; a rodada de verificação pede ao modelo para assumir o papel de revisor de segurança e criticar a própria saída. Esse processo de auto-crítica dirigida é mais eficaz do que simplesmente pedir "melhore o manifesto" — o modelo levanta pontos específicos (kubelet health checks, versão do Kubernetes) que não estavam nas instruções originais.

**Refinamento mais valioso:** O ponto 4 da verificação (kubelet health checks) é o tipo de problema que um engenheiro sem experiência específica em NetworkPolicy não pegaria na v1. A instrução "critique como um revisor de segurança experiente" produziu exatamente o nível de profundidade necessário.

**O que não mudou da v1 para v2:** A estrutura de dois manifestos (default-deny separado + permissões) ficou igual — é a abordagem correta e o modelo manteve na v2. Os seletores AND também foram confirmados como corretos pela verificação.
