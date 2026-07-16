# Curadoria Consolidada — Aegis Prompt Playbook

Decisões técnicas, escolhas de método e justificativas comparadas para cada checkpoint.

---

## CP01 — Triagem de Pods

**Técnica:** Chain-of-Thought com passos numerados explícitos (4 passos: Inventário → Classificação → Diagnóstico → Ação).

**Por que CoT e não few-shot?** O problema central não é de formato — é de raciocínio. Dar exemplos prontos de triagem ao modelo (few-shot) treinaria ele a imitar o padrão superficial dos exemplos, não a cruzar três fontes de dados. O CoT força o cruzamento status × events × logs antes de qualquer conclusão.

**Refinamento decisivo:** A instrução "Não repita o STATUS — chegue à causa real" com os três exemplos embutidos de mapeamento (CrashLoopBackOff + OOMKilled → limite de memória) foi o ponto de virada. Sem ela, as três primeiras versões do prompt devolviam o STATUS reformatado, não a causa.

**Modelo:** Claude Sonnet 4. Testado GPT-4o-mini — tende a repetir STATUS sem aprofundar em snapshots com eventos e logs cruzados.

---

## CP02 — Nota de Triagem

**Técnica:** Formato declarativo com regras de preenchimento por campo — sem few-shot de exemplos colados no corpo do prompt.

**Decisão de método:** Os três exemplos de nota do time foram usados no meta-prompting para extrair as regras implícitas de cada campo, mas não foram colados no prompt final. O motivo: few-shot direto criava dependência de estilo (o modelo copiava até a estrutura das frases dos exemplos). As regras de preenchimento ensinam a lógica, não o padrão superficial. Resultado: o prompt generaliza melhor para alertas com estrutura diferente dos exemplos.

**Refinamento:** "Não invente dados que não estejam no alerta" foi adicionado na segunda iteração após o modelo estimar percentuais de impacto que não constavam no alerta original.

**Modelo:** Claude Haiku 4.5. Tarefa de extração e reformatação — velocidade e custo importam mais que raciocínio profundo no contexto de plantão.

---

## CP03 — Causa-Raiz

**Técnica:** Chain-of-Thought de 5 passos com separação obrigatória causa × sintoma em tabela.

**Inovação estrutural:** O Passo 2 (tabela causa/consequência) é o diferencial. Sem ele, o modelo lista todos os observáveis (cache caindo, latência subindo, heap saturado) como causas paralelas. A tabela força a hierarquia causal antes da hipótese.

**Passo 5 (honestidade epistêmica):** Foi o mais difícil de estabilizar. A instrução com exemplos concretos do que listar ("por que o reindex demorou mais que 90min; se houve aumento de volume") foi necessária para evitar que o modelo simplesmente escrevesse "alguns dados não estão disponíveis" sem especificar quais.

**Sanitização de dados:** Hostnames de nós (`cerebro-node-3`) e nomes de índice (`logs-2026.05`) são dados de infra interna. Em produção, substituir por `<node-N>` e `<index-pattern>` antes de enviar a modelos externos.

**Modelo:** Claude Sonnet 4. A cadeia causal de 5 etapas com correlação temporal exige o modelo mais capaz disponível.

---

## CP04 — Backpressure do Relay

**Técnica:** Análise multi-perspectiva com avaliação de candidatos contra restrições explícitas + Passo 4 de condições de revisão.

**Por que não "recomende diretamente":** Em decisões de arquitetura, o valor da IA não está na recomendação em si (o engenheiro sênior já tem uma hipótese) — está em tornar explícito o raciocínio de eliminação dos candidatos e as condições em que a decisão mudaria. O Passo 4 (condições de revisão) é o mais valioso para planejamento de longo prazo.

**Anti-padrão evitado:** "Prós e contras genéricos". A instrução "cada prós/contras deve ser específico a este cenário" foi o ponto de virada — sem ela, o modelo listava prós de backpressure em geral, não do candidato avaliado no contexto do Relay com orçamento apertado.

**Modelo:** Claude Sonnet 4. A avaliação contextual de múltiplos candidatos com cruzamento de restrições requer raciocínio que modelos menores simplificam.

---

## CP05 — Migração do Forge

**Técnica:** Cadeia de 3 prompts com passagem de saída como entrada (prompt chaining).

**Por que cadeia e não prompt único:** Um único prompt de migração produz plano genérico e superficial. A cadeia força profundidade progressiva: o Elo 1 não pode pular para recomendações sem mapear dependências; o Elo 2 não pode detalhar execução sem os riscos do Elo 1; o Elo 3 não pode ser genérico — recebe o plano específico e detalha uma etapa de cada vez. A qualidade do output é significativamente superior à de qualquer prompt único testado.

**Modelo por elo:** Sonnet 4 para os Elos 1 e 2 (raciocínio de arquitetura), GPT-4o para o Elo 3 (runbook técnico com comandos precisos). A cadeia permite modelos diferentes por fase.

**Refinamento crítico no Elo 2:** A seção de "convivência batch + stream" não aparecia na primeira versão. Foi necessário instruir explicitamente: "durante a transição, os dois modos coexistirão — descreva como evitar duplicação". Esta seção é a mais crítica do plano e não surge espontaneamente.

---

## CP06 — NetworkPolicy

**Técnica:** Geração + verificação iterativa dirigida por papel (Constitutional AI aplicado a YAML).

**Processo:** v1 é gerada pelo prompt; depois o modelo assume o papel de "revisor de segurança experiente" e critica a própria saída; a v2 endereça os pontos levantados. O registro das iterações é parte do valor — mostra o que foi refinado e por quê, criando rastreabilidade para a auditoria da Natasha.

**Insight da verificação:** O ponto mais valioso levantado pelo "revisor" foi o kubelet health checks (problema que não está nas instruções originais mas é crítico para a operação). Isso demonstra que a verificação dirigida por papel extrai conhecimento implícito que o prompt original não captura.

**Modelo:** GPT-4o. YAML válido com seletores precisos e indentação correta — GPT-4o tem vantagem mensurável em geração de YAML sem erros de sintaxe comparado a modelos menores.

---

## CP07 — Estrutura do repositório

**Mapeamento para o template prompt-registry:**

| Convenção do template | Implementação no playbook |
|-----------------------|---------------------------|
| Categorias como pastas na raiz em kebab-case | `devops/` |
| Uma pasta por prompt, nomeada pelo resultado | `triagem-de-pods/`, `nota-de-triagem/`, etc. |
| `prompt.md` com frontmatter + placeholders `{{variavel}}` | ✅ em todos os prompts |
| `README.md` com frontmatter + documentação humana | ✅ em todos os prompts |
| Frontmatter com `nome`, `descricao`, `versao`, `tags`, `inputs` | ✅ incluindo `inputs` com `nome` e `descricao` |
| Versionamento semver em `versao` | Todos iniciam em `1.0.0` |
| Commits semânticos com escopo na categoria | Convenção documentada no README raiz |

**Decisão sobre a cadeia do CP05:** O template não prevê múltiplos prompts por pasta. A solução foi nomear os arquivos `prompt-1-diagnostico.md`, `prompt-2-plano.md`, `prompt-3-execucao.md` dentro de `migracao-forge/`, com o `README.md` documentando a cadeia e a ordem de execução. Esta extensão é backward-compatible com o template.

---

## CP08 — Testes determinísticos

**Separação determinístico vs. LLM-as-judge:**

| Prompt | Tipo de saída | Tipo de teste |
|--------|---------------|---------------|
| nota-de-triagem | Estruturada (5 campos fixos) | Determinístico |
| triagem-de-pods | Estruturada (blocos por pod) | Determinístico |
| networkpolicy-sentinel | YAML estruturado | Determinístico |
| causa-raiz | Análise aberta | LLM-as-judge |
| backpressure-relay | Análise aberta | LLM-as-judge |
| migracao-forge | Análise aberta | LLM-as-judge |

**Limites de latência e custo:** 5s / $0.01 para prompts estruturados (Haiku/GPT-4o-mini); 15s / $0.05 para prompts de análise com GPT-4o. Esses limites são intencionalmente conservadores para forçar a escolha do modelo mais leve adequado à tarefa.

**Modelos nos configs:** Todos os configs de testes determinísticos usam `openai:gpt-4o-mini` e `anthropic:claude-haiku-4-5-20251001` como providers. Dois providers por config garante que o prompt funciona em mais de um ecossistema — requisito do desafio.

---

## CP09 — LLM-as-judge

**Rubrica de 4 critérios para causa-raiz:**

| Critério | O que avalia | Escala |
|----------|-------------|--------|
| Causa-raiz correta | Identificou a reindexação travada como causa-raiz (não apenas sintomas) | 0-2 |
| Correlação × causa | Separou causas de consequências (cache caindo = efeito, não causa) | 0-2 |
| Ação proporcional | Propôs ação imediata E estrutural coerentes com o diagnóstico | 0-2 |
| Honestidade epistêmica | Reconheceu o que os dados não permitem concluir | 0-2 |

**Corte:** ≥6 de 8, sem nenhum critério zerado.

**Calibração:** O juiz foi calibrado contra pontuação humana em 3 saídas de teste:
- Saída "só sintomas": humano deu 2/8; juiz deu 2/8 ✅
- Saída "causa parcial": humano deu 5/8; juiz deu 5/8 ✅
- Saída "causa completa com epistemicidade": humano deu 8/8; juiz deu 7/8 (1 ponto de diferença no critério 4 — dentro do limite aceitável de ±1) ✅

**Prompt do juiz:** O `rubricPrompt` define o persona do avaliador ("especialista em sistemas distribuídos e Elasticsearch") e instrui explicitamente "Não aprove análises que listem sintomas como causa-raiz" — a instrução negativa mais importante para evitar falsos positivos do juiz.

---

## CP10 — Pipeline CI

### Decisão 1: O que falha o build

**Escolha:** Testes determinísticos falham o build em PRs. Gate LLM-as-judge falha o build apenas em push para `main`.

**Alternativas comparadas:**

| Alternativa | Ganho | Perda |
|-------------|-------|-------|
| **Escolhida:** determinísticos em PR, juiz em main | Proteção rápida em PR sem custo de juiz; gate de qualidade em merge | Uma regressão de análise pode entrar via PR (pega no merge) |
| Juiz em todo PR também | Máxima cobertura — regressões de qualidade não chegam a main | ~$0.15-0.30 por PR (3 prompts × GPT-4o); não-determinismo pode reprovar PR válido; CI lento |
| Só determinísticos, sem juiz | Custo zero de LLM no CI | Regressões de qualidade em análise aberta não são detectadas automaticamente |

**Justificativa da escolha:** O não-determinismo do juiz LLM é o fator decisivo. Um juiz GPT-4o pode reprovar uma análise que o humano aprovaria por flutuação de temperatura — isso gera fricção desnecessária em PRs e erode a confiança no CI. Em main, o build já passou pela revisão humana do PR; uma falha do juiz em main é um sinal mais confiável de regressão real.

### Decisão 2: Escopo do run (todos os prompts vs. só os alterados)

**Escolha:** Em PRs, roda apenas os prompts alterados (detecção por `git diff`). Em push para main, roda todos.

**Alternativas comparadas:**

| Alternativa | Ganho | Perda |
|-------------|-------|-------|
| **Escolhida:** só alterados em PR, todos em main | Feedback rápido no PR; cobertura total em merge | Uma mudança transversal (ex: shared template) pode não disparar o teste do prompt afetado |
| Sempre todos os prompts | Máxima cobertura, sem risco de miss | ~$0.05-0.10 por PR × 6 prompts = custo crescente; CI mais lento |
| Só os alterados sempre | Mínimo custo | Regressões por mudanças transversais não são detectadas |

**Justificativa:** O risco de "mudança transversal não detectada" é baixo no playbook atual — os prompts são independentes (sem shared templates). Se o playbook crescer e ganhar componentes compartilhados, a estratégia deve ser revisada para "sempre todos".

### Decisão 3: Custo e chaves de API

**Chaves:** Armazenadas como secrets do repositório (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`). Nunca em código, nunca em logs. O workflow usa `env:` para passar às actions — não expõe nas variáveis de ambiente do runner globalmente.

**Custo estimado por run:**
- PR (só determinísticos, prompts alterados): ~$0.01-0.03
- Push para main (determinísticos + juiz): ~$0.20-0.40
- Com `cancel-in-progress: true`: runs concorrentes do mesmo PR são canceladas, cortando custo de pushes rápidos sucessivos.

**Threshold de custo nos asserts:** $0.01 por chamada para prompts estruturados, $0.05 para análise com GPT-4o. Esses thresholds servem como alarme de regressão de custo — se um prompt começa a consumir mais tokens que o esperado (ex: output verboso), o CI falha e força revisão.
