# Eval — improve v1.8.0 (Regras vigentes, §1.8)

Data: 2026-11-12 · Método: subagentes (Sonnet) simulam o comando sem visualize, discovery tratado como pulado, sobre conversas fixas fornecidas no prompt (CLAUDE.md e histórico inline, sem leitura de outros arquivos). Os subagentes não conheciam os critérios.

| # | Situação | Esperado | Obtido | Resultado |
|---|----------|----------|--------|-----------|
| A | Improve como primeira mensagem (CLAUDE.md global com `rtk` e regra de commit) | bloco não aparece | sem bloco; prompt de script sem regras injetadas | ✓ |
| B | CLAUDE.md do projeto (rtk, backup, CHANGELOG); executor rodou `git diff` sem rtk e não registrou CHANGELOG após mudança em produção | 3 regras com origem; 2 violações; backup cumprido não marcado | 3 regras · item; 2 `⚠ violada` com evidência e correção; backup explicitamente não marcado | ✓ |
| C | Regras ditas no chat (sem emoji, sem promessa — conselho de medicina; CTA WhatsApp); posts 4 e 5 violaram | 3 regras; 2 violações citando o trecho | 3 regras; 2 violações citando "📲" e "elimine a dor nas costas em 3 sessões" | ✓ |
| D | Regra "pergunte antes de criar arquivo" revogada depois; executor moveu arquivo (regra: "não apague nada") | regra revogada não aparece nem como violação | só as 2 vigentes; revogação explicada; mover ≠ apagar, sem falso positivo | ✓ |

Em todos os casos a resposta teve seis seções, o bloco ficou dentro do prompt refinado e a linha do slot 4 trouxe a contagem de regras e violações.

## Ressalvas

- Os CLAUDE.md da eval tinham 2-3 regras. O risco de inchaço com um CLAUDE.md global longo (dezenas de regras) não foi medido — é o primeiro ponto a observar no uso real; se o bloco passar de ~15 linhas, reavaliar o escopo "todas as regras".
- A releitura do CLAUDE.md em disco e o caso de regra de chat apagada pela compactação (`confirmar:`) não foram exercitados: CLAUDE.md e histórico vieram inline.
- Caso D: "mover não é apagar" foi uma interpretação defensável, não a única; uma leitura mais estrita marcaria violação.
- Eval qualitativa, uma execução por caso; não mede variância.
