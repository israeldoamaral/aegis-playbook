# Evidência de execução real — promptfoo eval

**Data:** 2026-07-27 / 2026-07-28
**Executor:** promptfoo 0.121.19 (Node 20.20.0), providers `openai:gpt-4o`, `openai:gpt-4o-mini`, `anthropic:claude-haiku-4-5-20251001`, `--no-cache`.
**Por quê este arquivo existe:** antes desta execução, nenhum resultado real de `promptfoo eval` — nem a saída do juiz de causa-raiz — existia no repositório, e a única run do GitHub Actions terminou com os testes determinísticos e o gate LLM-as-judge em `skipped`.

Este documento tem duas partes: (1) três bugs reais encontrados na primeira rodada, que foram corrigidos nos `promptfooconfig.yaml`/workflow; (2) o resultado final, pós-correção, rodado de ponta a ponta.

---

## Resultado final (pós-correção, `.json` nesta pasta = saída bruta do CLI)

| Suíte | Tipo | Resultado real | Falhas restantes |
|---|---|---|---|
| `nota-de-triagem` | determinístico | ✅ 6/6 (100%) | — |
| `triagem-de-pods` | determinístico | ⚠️ 2/6 (33%) | 100% das falhas são `latency` (threshold 5000ms; real 5250–6581ms) |
| `networkpolicy-sentinel` | determinístico | ⚠️ 0/2 (0%) | 100% das falhas são `latency` (threshold 5000ms; real 10454–12061ms) |
| `causa-raiz` | LLM-as-judge | ✅ 1/1 APROVADO | — (rodou 2x antes disso e falhou por `latency` real de 20-23s > 15000ms; ver Achado 2) |
| `backpressure-relay` | LLM-as-judge | ✅ 1/1 APROVADO | — |
| `migracao-forge` | LLM-as-judge | ✅ 1/1 APROVADO | — |

**Nenhuma falha restante é bug de config.** Todas são o assert `latency` comparando contra thresholds que se mostraram apertados demais para a latência real dos providers em uso normal (sem cache, sem retry). Fica como decisão do time: afrouxar os thresholds ou investigar a latência.

---

## Achado 1 — Os 3 gates LLM-as-judge nunca recebiam a rubrica nem a análise a avaliar (bug mais grave, corrigido)

**Sintoma original:** as 3 suítes (`causa-raiz`, `backpressure-relay`, `migracao-forge`) reprovavam 100% das vezes com `"Could not extract JSON from llm-rubric response"`, antes de considerar qualquer mérito.

**Causa raiz real** (mais profunda do que o sintoma sugeria — descoberta lendo `graders-Qedd_R2U.js` da instalação e inspecionando o `requestBody` real enviado à OpenAI via `LOG_LEVEL=debug`): quando um `rubricPrompt` customizado é definido, ele **substitui inteiramente** o prompt padrão de grading do promptfoo — inclusive as variáveis `{{ output }}` (a resposta do modelo a ser avaliada) e `{{ rubric }}` (o texto de critérios definido em `assert[].value`), que só são injetadas se o `rubricPrompt` as referenciar explicitamente via Nunjucks. Os 3 `rubricPrompt` originais eram só instruções de persona ("Você é um avaliador técnico sênior...") sem `{{ output }}` nem `{{ rubric }}` em lugar nenhum.

**Consequência prática, confirmada nos dois testes abaixo:**
- Para `causa-raiz`: o modelo-juiz recebeu *apenas* a persona, sem rubrica nem análise, e respondeu literalmente "Claro, estou pronto para avaliar... Por favor, forneça a análise que você gostaria que eu avaliasse." — daí o parser não achar JSON.
- Para `backpressure-relay` e `migracao-forge`: o mesmo problema estrutural existia, mas o modelo **não recusou** — produziu um veredito REPROVADO com justificativa que *parecia* específica ("A análise não abordou as restrições específicas do cenário...") sem nunca ter visto o cenário real. Ou seja, o gate estava reprovando com base em texto confabulado, não em avaliação real — isto é mais grave que uma simples falha de parsing, porque falha silenciosamente com aparência de legítimo.

**Correção aplicada:** os 3 `rubricPrompt` agora incluem blocos explícitos `<Análise a avaliar>{{ output }}</Análise a avaliar>` e `<Rubrica>{{ rubric }}</Rubrica>`, mais uma instrução de formato de saída em JSON (`{"pass": ..., "score": ..., "reason": ...}`) ao final. Confirmado via debug log que o tamanho do prompt de grading saltou de ~150 tokens (persona isolada) para ~1500–2000 tokens (persona + rubrica completa + análise completa) depois da correção, e as 3 suítes agora aprovam com justificativas específicas e grounded no conteúdo real (`causa-raiz.json`, `backpressure-relay.json`, `migracao-forge.json` nesta pasta).

---

## Achado 2 — `promptfoo eval --ci` não existe na versão instalada (0.121.19), corrigido

`.github/workflows/prompt-ci.yml` rodava `promptfoo eval ... --ci` nos 4 jobs de teste. Essa flag foi removida/renomeada em versões recentes do promptfoo — o CLI sai com `error: unknown option '--ci'` antes de rodar qualquer teste. Isto explica a run mais recente do GitHub Actions àquela data (commit `04a5a01`, run id `30318281241`): os 6 jobs de teste rodaram — não foram skipped — mas todos falharam na etapa `promptfoo eval`, antes de qualquer chamada a modelo.

**Correção aplicada:** removida a flag `--ci` das 4 chamadas em `prompt-ci.yml`. O exit code não-zero em caso de falha de asserção já é o comportamento padrão do `promptfoo eval` sem essa flag (confirmado nas execuções locais: exit code não-zero sempre que há falha).

---

## Achado 3 — Assertions `javascript` de uma linha disparavam um bug de duplo `return` no promptfoo, corrigido

Em `networkpolicy-sentinel/promptfooconfig.yaml`, 3 das 5 assertions `type: javascript` eram blocos YAML `|` com uma única linha de código (`return /5432/.test(output);`). O promptfoo remove espaços/quebras de linha finais antes de checar se sobrou algum `\n` interno para decidir entre "corpo de função pronto" vs "expressão nua a envolver em `return (...)`". Como essas 3 assertions tinham só uma linha, depois do trim não sobrava `\n` — o promptfoo tratava como expressão nua e envolvia em `return`, gerando `return return /5432/.test(output);`, um `SyntaxError`. Confirmado lendo `evaluator-CR8Peu41.js` (função `buildFunctionBody`) e reproduzido nas 3 falhas idênticas na primeira rodada.

**Correção aplicada:** as 3 assertions viraram expressões nuas de uma linha (`value: "/5432/.test(output)"`, sem `return` e sem bloco `|`), o mesmo padrão de valor único-linha que o promptfoo já trata corretamente. Confirmado: depois da correção, a mesma asserção passou a retornar `"Custom function returned false"` quando o conteúdo realmente não batia — ou seja, sinal real, não mais erro de sintaxe.

---

## Achado 4 (não é bug) — Falhas de `latency` são reais, não simuladas

`defaultTest.assert` em `nota-de-triagem`, `triagem-de-pods` e `networkpolicy-sentinel` define `threshold: 5000` (5s); `causa-raiz`, `backpressure-relay` e `migracao-forge` usam `15000`/`20000`. Em múltiplas execuções reais (sem cache), `gpt-4o-mini`/`claude-haiku-4-5` levaram entre 5,2s e 12s para os testes determinísticos, e `gpt-4o` levou até 22,7s para a análise de causa-raiz — acima dos respectivos thresholds em boa parte das execuções. Isso não foi alterado: é uma decisão de calibração (threshold vs. latência real de primeira chamada, sem cache/warm-up) que cabe ao time, não a mim.

---

## O que foi alterado no repositório

- `.github/workflows/prompt-ci.yml`: removida a flag `--ci` (Achado 2).
- `devops/causa-raiz/promptfooconfig.yaml`, `devops/backpressure-relay/promptfooconfig.yaml`, `devops/migracao-forge/promptfooconfig.yaml`: `rubricPrompt` agora inclui `{{ output }}` e `{{ rubric }}` e instrução de formato JSON (Achado 1).
- `devops/networkpolicy-sentinel/promptfooconfig.yaml`: 3 assertions `javascript` reescritas como expressão de uma linha sem `return` (Achado 3).
- Nenhum outro arquivo (`prompt.md`, docs de curadoria `cp0X`) foi alterado.
- Nenhum push foi feito ao repositório remoto até aqui — as mudanças estão só no working tree local.

## Nota sobre `docs/execucoes/cp03-causa-raiz.md`

O "Output real" documentado ali é anterior a esta execução e não corresponde a uma run de `promptfoo eval` registrada em lugar nenhum do repositório — a seção de Curadoria não menciona ter rodado o gate. Rodado hoje sob o `rubricPrompt` **original** (antes da correção do Achado 1), o mesmo texto teria reprovado por erro de parsing, não por mérito. Isso não foi alterado neste commit — fica como decisão do autor se quer marcar aquele documento como narrativa/exemplo ilustrativo em vez de "output real".
