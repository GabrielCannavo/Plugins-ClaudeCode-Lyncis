# lyncis-kit

Plugin pessoal com quatro peças que trabalham juntas no ciclo de vida de um
projeto no Claude Code / Cowork.

| Peça | Tipo | Quando | Invocação |
|---|---|---|---|
| `improve` | comando | Refinar um rascunho de prompt antes de usar | `/lyncis-kit:improve <rascunho>` |
| `configurar-projeto` | skill | Uma vez, no início do projeto (ou em projeto sem CLAUDE.md) | "configura esse projeto" |
| `encerrar-sessao` | skill | Fim de toda sessão | "encerra a sessão", "fecha aí" |
| `revisar-ambiente` | skill | Quando a `encerrar-sessao` sugerir, ou sob demanda | "revisa o ambiente" |

## Como as três skills se conectam

```
configurar-projeto ──grava──▶ CLAUDE.md (bloco <!-- ambiente:contrato -->)
                              .claude/settings.json
                              .claude/ambiente-log.md (zerado)

encerrar-sessao ──lê──▶ contrato (fonte de normas)
                ──aplica──▶ documentação exigida pela norma (relata o que preencheu)
                ──propõe──▶ melhorias de skill (gate) → aplica as aprovadas
                ──grava──▶ .claude/handoff.md   (sobrescrito por sessão)
                ──grava──▶ .claude/ambiente-log.md (acumula evidência + contador)
                ──sugere──▶ revisar-ambiente quando:
                            ≥3 observações novas desde a última revisão, OU
                            alguma observação que voltou a ocorrer (2+ sessões), OU
                            5 encerramentos desde a última revisão

revisar-ambiente ──lê──▶ log + contrato + settings
                 ──propõe──▶ diffs com evidência (gate)
                 ──fecha──▶ log (tratadas, expiradas, contador zerado)
```

Regra comum às três: **nada é escrito no projeto sem aprovação item a item**,
com uma exceção: a `encerrar-sessao` aplica direto a documentação que uma norma
escrita do projeto exige, e relata arquivo a arquivo o que preencheu. Edição de
skill e de CLAUDE.md pela `revisar-ambiente`/`configurar-projeto` continuam com
gate. As demais escritas mecânicas são `handoff.md`, `ambiente-log.md` e as duas
linhas de `.gitignore` que os cobrem.

## Arquivos que o kit cria no projeto

| Arquivo | Quem cria | Versionado? |
|---|---|---|
| `CLAUDE.md` (com bloco de contrato) | `configurar-projeto` | sim |
| `.claude/settings.json` | `configurar-projeto` | sim |
| `.claude/handoff.md` | `encerrar-sessao` | não |
| `.claude/ambiente-log.md` | `encerrar-sessao` / `configurar-projeto` | não |

## Instalação e atualização automática

O kit é distribuído pelo marketplace `gabriel-local`, no repositório
`GabrielCannavo/Plugins-ClaudeCode-Lyncis`. Instalar a partir do repositório (e
não de um arquivo `.plugin`) é o que permite atualização sem reinstalar.

**Claude Code:**

```
/plugin marketplace add GabrielCannavo/Plugins-ClaudeCode-Lyncis
/plugin install lyncis-kit@gabriel-local
```

Depois: `/plugin` > Marketplaces > `gabriel-local` > **Enable auto-update**
(vem desligado para marketplaces de terceiros).

**Cowork / app desktop:** Customize > Plugins > Add > Add marketplace, com a URL
do repositório; ligar **Sync automatically** ou usar **Check for updates**. Se
o repositório for privado, é preciso dar acesso à GitHub App da Claude.

### Regra de release

O campo `version` do `.claude-plugin/plugin.json` é o que as máquinas comparam.
**Push sem subir a versão não chega a ninguém.** Isso é proposital: commit de
rascunho não vira atualização. Para publicar: subir `version` no `plugin.json`,
registrar no changelog abaixo, commit e push. A versão fica **só** no
`plugin.json` — a entrada no `marketplace.json` não declara `version`, porque
quando os dois existem o `plugin.json` vence sem aviso e os números divergem.

## Migração

Este plugin substitui o plugin `improve` avulso e a skill `encerrar-sessao`
instalada separadamente. Desinstale os dois antes de usar o kit para não ter
duas versões disputando o mesmo gatilho. A invocação do improve muda de
`/improve:improve` para `/lyncis-kit:improve`.

## Changelog

### v2.0.0

- `improve` v2.0.0: a seção "Skills sugeridas" vira **Recursos sugeridos** (§5) — de 0 a 3 skills, ferramentas, agentes, conectores, recursos visuais ou de orquestração, escolhidos **só do inventário da sessão** (ferramentas carregadas e adiadas, skills, agentes, conectores conectados), nunca de memória. Nova §5.2: o próprio improve usa o inventário na interação (formulário do discovery, complemento visual que ajude a decidir), sempre com degradação para texto e sem usar orquestração para executar o rascunho. Eval: `docs/superpowers/evals/2026-11-30-improve-recursos-sugeridos.md`.

### v1.4.0

- `encerrar-sessao`: a documentação exigida por norma do projeto passa a ser **aplicada direto** no estágio 3, sem gate, e o relatório mostra arquivo a arquivo a norma e o trecho preenchido. Limites: só edita arquivo existente ou cria o que a norma manda criar; nunca chuta decisão que a sessão não tomou (vira Pendência). O `.gitignore` de handoff/log também é aplicado direto.
- Melhorias de skill continuam com gate (estágio 4); após a aprovação, o estágio 5 aplica sem perguntar de novo e mostra o diff efetivamente aplicado. Sem proposta de skill, o encerramento roda inteiro numa resposta.

### v1.3.0

- `improve` v1.8.0: nova §1.8 **Regras vigentes**. Sempre que o improve roda numa conversa com histórico, o prompt refinado ganha o bloco `Regras vigentes:` com todas as regras em vigor do CLAUDE.md (relido na hora), dos documentos que a conversa adotou como norma e das instruções dadas no chat, cada uma com origem. Violações já ocorridas aparecem como `⚠ violada`, só com evidência visível na conversa; regras revogadas não contam. Regra de chat que a compactação apagou entra como `confirmar:`, nunca reconstruída de memória. Eval: `docs/superpowers/evals/2026-11-12-improve-regras-vigentes.md`.

### v1.2.2

- `improve`: descrição explicita o refinamento sem executar o rascunho; auditoria cobre os 13 slots e a reescrita reforça que lacunas não autorizam inventar requisitos.
- Preserva discovery, 13 slots e as seis seções da resposta.

### v1.2.1

- `improve` v1.7.1: subagentes e esforço da sessão passam a ser decididos separadamente. O esforço só sobe quando o executor precisa orquestrar (dividir, conciliar, redespachar); conferir o retorno dos subagentes vira armadilha, não esforço. Origem: eval de 2026-11-03, caso 2.

### v1.2.0

- `improve` v1.7.0: nova seção **Configuração sugerida** (sexta seção da resposta) recomenda modelo e esforço da sessão (baixo · médio · alto · extra · máximo), fora do prompt refinado. Modelo adaptativo ao host (Claude → só Claude; Codex → só Codex). Régua: esforço = quanto a tarefa precisa de interação vs. decisões autônomas (heurística ainda não validada).
- Slot 13 **Subagentes**: decide se a execução delega a subagentes, escolhendo só entre os instalados na sessão; quando sim, o prompt refinado ganha o bloco `Subagentes:`.

### v1.1.0

- `improve` v1.6.0: dois slots novos na auditoria. **Esforço** (11) classifica a tarefa em baixo/médio/alto por quatro fatores (causa conhecida, reversibilidade, escopo, custo do erro); em médio/alto o prompt refinado ganha 1-3 **armadilhas** específicas da tarefa. **Postura** (12) descreve como o executor trabalha, sempre como comportamento verificável, separada do Papel (que é fixo na sessão).
- Nova regra de **correção de rumo** (§2.1): quando o rascunho corrige a sessão em andamento, o improve lê a conversa e escreve a postura como "Pare de X. Passe a Y.", com o X citando o que aconteceu de fato; sem histórico, pergunta.
- Spec: `docs/superpowers/specs/2026-10-09-improve-esforco-design.md`.

### v1.0.1

- `improve` v1.5.1: o formulário do discovery passa a ter uma sequência obrigatória (buscar `read_me` e `show_widget` pelo nome, ler o guia `elicitation`, chamar `show_widget` com `title`, `loading_messages` e o HTML em `widget_code`) e uma conferência da própria chamada antes de dizer "formulário acima".
- Toda rodada termina com "Se o formulário não aparecer, me avise que eu tento renderizar novamente." Se a pessoa avisar, a skill refaz a sequência uma vez; num segundo aviso, manda as perguntas em texto numerado.
- Origem: 08/10/2026, conversa em que o `show_widget` foi chamado com o HTML num campo `summary`, sem `widget_code`. A ferramenta respondeu "rendered", nada apareceu e o modelo escreveu "formulário acima".

### v1.0.0

- Consolida `improve` v1.5.0 (sem alteração de conteúdo) e `encerrar-sessao`.
- `encerrar-sessao`: novo log de ambiente acumulativo (`.claude/ambiente-log.md`)
  com contador idempotente por sessão; gatilho híbrido para sugerir
  `revisar-ambiente`; estágio 4 passa a propor diff contra a fonte de skills de
  plugin com marketplace local, em vez de só registrar observação.
- Nova skill `revisar-ambiente`: verificações factuais F1–F7 + evidência
  recorrente do log; não cria hook, não amplia permissão para segredos, não
  edita SKILL.md.
- Nova skill `configurar-projeto`: inventário, descoberta, CLAUDE.md ≤ 80 linhas
  com contrato do ambiente, governança mínima, modo adoção para projeto com
  CLAUDE.md existente.
