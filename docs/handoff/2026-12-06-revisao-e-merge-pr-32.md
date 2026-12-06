---
titulo: Handoff — 2026-12-06 (revisão e merge do PR #32)
proposito: Passar o contexto desta sessão para a próxima
status: vigente
atualizado: 2026-12-06
mantido-por: /handoff
relacionados: [2026-12-06-perguntas-em-aberto-fase-4.md, ../specs/000-visao-mvp.md, ../requisitos/regras-de-negocio.md, ../requisitos/rastreabilidade.md]
---

# Handoff — 2026-12-06 (revisão e merge do PR #32)

## Onde estamos
Fase 4 (produto e requisitos), ainda sem código. Os PRs #32 (`4516374`) e #33 (`0159e9a`, este handoff) foram mergeados
na `develop`, que está atualizada localmente. As branches locais da sessão foram apagadas; as remotas
`docs/perguntas-em-aberto-fase-4` e `docs/handoff-2026-12-06` continuam no GitHub.

## Feito
- Revisão (`/revisar`) em três rodadas sobre o PR #32; decididas, uma a uma, as questões 🟡 (`ed5d4b7`, `c3b0d4d`, `a408dbe`, `50185fc`, `acd39e5`).
- Regras: RN-25 (texto digitado é texto simples, com definição de link), limite de reenvio para todo e-mail existente (RN-09), marcador do navegador por pesquisa e só com o dia (RN-05), CSV com tabulação e retorno de carro (RN-24).
- Novos: UC-11 (excluir rascunho), UC-01 E7, RF-01 CA-9, RF-02 CA-8 a CA-11, RF-04 CA-8; spec e matriz com 46 critérios.
- Spec 000 registra que as mudanças de 2026-12-06 foram aprovadas pelo dono. Vídeo para o respondente: fora do MVP (spec e roadmap).

## Em andamento
Nada pela metade. As edições de docs estão commitadas e mergeadas.

## Próximo passo
A `develop` local já está atualizada. Abrir a decisão da stack em ADR (`/registrar-adr`, com 2 ou 3 opções e prós e
contras) e, só então, escrever `docs/requisitos/requisitos-nao-funcionais.md`. A licença do TFA e do SUS (dono) bloqueia a
feature 2. Apagar as duas branches remotas pelo botão "Delete branch" dos PRs #32 e #33 (o hook `protect-push` bloqueia `git push --delete`).

## Decisões
- Sem ADR novo. Decisões do dono nas RN, na spec e no roadmap (ver RN-05, RN-09, RN-24, RN-25 e UC-11).
- O dono dispensou uma quarta rodada de `/revisar` antes do merge, de forma expressa no chat (exceção ao CLAUDE.md §6).

## Problemas
- Última revisão com 6 🟡 (corrigidos, sem nova rodada para conferir) e cerca de 13 🔵 sem tratar.
- A explicação do dono sobre a RN-11 (passo 8 do `/revisar`) não aconteceu.
- Perguntas abertas: limite por origem da tentativa e do envio de e-mail (RN-15); V2 ou V3 depois de excluir rascunho (UC-11); RN-10 × LGPD; campos adaptáveis (RN-04) e aviso (RN-08).
- UC-01 E4 e E6 e outras 13 exceções seguem como "proposta minha".
- O hook `protect-merge` bloqueia `gh pr create` quando o título ou o corpo tem a palavra "merge" (falso positivo, DEBT-002); evitar a palavra.
- "Minha percepção" em `docs/estudo-de-caso/sessoes/2026-12-06.md` segue `_a preencher_` (só o dono preenche).
- Nenhum ERR novo.

## Estado da verificação
`scripts/verify.sh test` em 2026-12-06 19:54:
- Resultado: passou (testes dos scripts ok; nenhuma stack detectada, então nenhum teste de código rodou).
- Dívidas abertas: DEBT-001 a DEBT-003 (ver docs/DEBT.md).
