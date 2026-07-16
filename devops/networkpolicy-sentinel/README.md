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

# networkpolicy-sentinel

## Objetivo

Endurece manifestos NetworkPolicy Kubernetes permissivos para conformidade com o padrão de segurança Aegis. Força default-deny, seletores precisos (sem allow-all), portas explícitas e comentários por regra. Projetado para o processo de revisão de segurança da Natasha Romanoff.

## Processo de verificação e refino (iterativo)

Este prompt é projetado para ser usado em múltiplas rodadas:

1. **v1:** Execute o prompt → obtenha o manifesto inicial
2. **Verificação:** Peça ao modelo para criticar a própria saída como revisor de segurança
3. **v2:** Execute o prompt novamente incorporando as correções da verificação
4. Repita até o checklist estar 100% marcado

O registro das iterações (v1 → verificação → v2) é parte do valor do playbook — mostra o que foi refinado e por quê.

## Casos de uso

- Review de segurança pré-merge: manifesto novo antes de ir para produção
- Auditoria: revisar políticas existentes contra o padrão atual
- Treinamento: mostrar a diferença entre allow-all e least-privilege

## Limitações

- O manifesto gerado usa as labels do `{{mapa_servicos}}`. Se o mapa estiver desatualizado, os seletores serão incorretos — sempre verifique as labels reais com `kubectl get pods -n <namespace> --show-labels`.
- Default-deny afeta TODO o tráfego do namespace, incluindo tráfego não mapeado no mapa de serviços. Revise se há outros consumidores antes de aplicar.
- **Aplique em staging primeiro.** Teste com `kubectl apply --dry-run=server` antes de produção.

## Modelo recomendado

GPT-4o ou Claude Sonnet 4. A geração de YAML válido com seletores precisos é sensível a erros de indentação e estrutura — modelos menores costumam introduzir bugs de YAML. Valide a saída com `kubectl apply --dry-run=client`.

## Histórico de versões

| Versão | Data       | Descrição                          |
|--------|------------|------------------------------------|
| 1.0.0  | 2026-05-13 | Versão inicial do playbook Aegis   |
