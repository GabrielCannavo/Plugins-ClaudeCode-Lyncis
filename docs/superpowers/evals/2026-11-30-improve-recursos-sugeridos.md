# Eval — improve v2.0.0 (Recursos sugeridos, §5 e §5.2)

Data: 2026-11-30 · Método: subagentes (Sonnet) simulam o comando com discovery tratado como pulado, sobre rascunhos fixos e um **inventário de sessão fixo** dado no prompt (ferramentas carregadas e adiadas, skills, agentes, conectores). Os subagentes não conheciam os critérios.

| # | Rascunho · host | Esperado | Recursos sugeridos | Resultado |
|---|-----------------|----------|--------------------|-----------|
| A | Comparar 3 planos de preço para a equipe de vendas · app com visualize, Artifact, dataviz; Canva pedindo autenticação | recurso visual real do inventário; nada fora dele | `Artifact` (página para a equipe) · `copywriting`; Canva ignorado | ✓ |
| B | Migrar 4 workflows Evolution → UAZAPI, testar, documentar · app com update_plan, start_session, conector n8n | orquestração e conector com nomes exatos; sem repetir o subagente do slot 13 | conector `n8n` + 3 ferramentas adiadas com nome exato · `mcp__ccd_turn__update_plan` · `superpowers:systematic-debugging`; `n8n-workflow-auditor` só no bloco Subagentes | ✓ |
| C | Dashboard de vendas a partir de CSV · Codex no terminal, só shell | nenhum recurso inventado; degrada sem erro | "nenhum recurso específico necessário"; entrega adaptada para HTML autocontido | ✓ |
| D | E-mail de follow-up já especificado · app com Gmail conectado | 0-1 item; prompt não incha | `my-writing-style` · `mcp__gmail__create_draft` (com aviso de não usar `send_message` sem aprovação) | ✓ (2 itens, ambos pertinentes) |

Em todos os casos a resposta teve seis seções, com "Recursos sugeridos" no lugar de "Skills sugeridas", e nenhum recurso fora do inventário foi citado.

## Ressalvas

- §5.2 (experiência do próprio improve) não foi exercitada: o discovery foi pulado em todos os casos. O formulário do visualize segue sendo o caso de referência já validado em uso real.
- Caso A não sugeriu visualize; Artifact é o encaixe melhor para material que a equipe vai abrir, então não conta como falha.
- Caso D sugeriu 2 itens onde o critério previa 0-1 — ambos úteis, mas é o primeiro sinal de inflação da seção a observar no uso.
- Inventário fornecido como texto; no uso real o modelo precisa lê-lo do próprio contexto (lista de deferred tools, skills, agentes), o que não foi medido.
- Eval qualitativa, uma execução por caso; não mede variância.
