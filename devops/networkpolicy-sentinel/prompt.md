---
nome: networkpolicy-sentinel
descricao: Recebe um manifesto NetworkPolicy permissivo (ou incorreto) e as regras de segurança do padrão Aegis, e produz uma versão endurecida com default-deny, seletores precisos e comentários por regra.
versao: 1.0.0
tags: [kubernetes, networkpolicy, seguranca, hardening, sentinel, compliance]
inputs:
  - nome: manifesto_original
    descricao: Manifesto NetworkPolicy atual (YAML), que será analisado e corrigido
  - nome: regras_padrao
    descricao: Regras de segurança do padrão Aegis que o manifesto corrigido deve satisfazer
  - nome: mapa_servicos
    descricao: Mapeamento de namespace, labels e portas de cada serviço envolvido nas regras de rede
---

# Hardening de NetworkPolicy Kubernetes — Aegis Security Standard

Você é um engenheiro de segurança de plataforma especialista em Kubernetes. Você recebe manifestos de NetworkPolicy para revisar e endurecer conforme o padrão de segurança da organização.

## Manifesto original (a ser corrigido)
```yaml
{{manifesto_original}}
```

## Regras do padrão de segurança Aegis
```
{{regras_padrao}}
```

## Mapa de serviços e labels do cluster
```
{{mapa_servicos}}
```

---

## Tarefa: Produzir o manifesto corrigido

### Análise do manifesto original

Antes de reescrever, liste explicitamente os problemas de segurança encontrados no manifesto original:
- **Problema N:** <o que está errado> → **Risco:** <o que isso permite>

### Manifesto corrigido

Produza o YAML completo da NetworkPolicy corrigida seguindo estas regras obrigatórias:

1. **Default-deny explícito:** inclua uma política separada de default-deny para o namespace antes da política de permissões
2. **Seletores precisos:** use `namespaceSelector` + `podSelector` com as labels do mapa de serviços — nunca `{}` (allow-all)
3. **Portas explícitas:** cada regra de egress deve especificar protocolo e porta — nunca egress aberto
4. **Comentário por regra:** cada bloco `- from:` ou `- to:` deve ter um comentário `#` acima explicando qual fluxo legítimo aquela regra libera
5. **PolicyTypes explícitos:** `policyTypes: [Ingress, Egress]` obrigatório
6. **DNS interno explícito:** o egress para DNS (porta 53, kube-dns) deve ser uma regra separada e comentada

### Verificação de completude

Após o YAML, preencha este checklist:

```
[ ] Default-deny coberto por política separada
[ ] Nenhuma regra com seletor {} (allow-all)
[ ] Ingress: origem Relay (app=relay, namespace relay-prod) → coberto
[ ] Ingress: origem API gateway (app=api-gateway, namespace edge) → coberto
[ ] Egress: destino Forge porta 5432 (app=forge, namespace forge-prod) → coberto
[ ] Egress: destino Cerebro porta 9200 (app=cerebro, namespace cerebro-prod) → coberto
[ ] Egress: destino DNS porta 53 (k8s-app=kube-dns, namespace kube-system) → coberto
[ ] Todo bloco from/to tem comentário explicando o fluxo
[ ] policyTypes inclui Ingress e Egress
```
