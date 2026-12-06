---
titulo: Handoff — 2026-12-06 (fase 4: perguntas em aberto)
proposito: Passar o contexto desta sessão para a próxima
status: vigente
atualizado: 2026-12-06
mantido-por: /handoff
relacionados: [../specs/000-visao-mvp.md, ../requisitos/regras-de-negocio.md, ../requisitos/casos-de-uso/README.md, ../produto/glossario.md]
---

# Handoff — 2026-12-06 (fase 4: perguntas em aberto)

## Onde estamos
Fase 4 (produto e requisitos), ainda sem código. Branch `docs/perguntas-em-aberto-fase-4`, com o PR #32 aberto
para a `develop`; os 21 commits desde o PR #30 (`de53a99`) estão enviados (incluindo `a408dbe`, `50185fc` e a correção da terceira revisão). A árvore está limpa.

## Feito
- Versionamento da pesquisa: RN-10 a RN-12, glossário "Versão da pesquisa", UC-09 e critérios na spec (`1ab001f`, `31b7375`, `6893132`, `9a9f0d8`).
- Publicar e encerrar repetidos: UC-04 E2, UC-08 E1 e E2 (`b70cf4b`).
- Conta: RN-13 a RN-16 (senha, resposta neutra, bloqueio, sessão) e ajuste da RN-09 (`8f44fff`).
- Montar e pausar: RN-17 a RN-19, UC-10 e ajustes nos UC-03, 04, 08 e 09 (`1004c99`, `b8a86a7`).
- Responder: RN-20 e RN-21 (`1a64934`). Resultados e exportação: RN-22 a RN-24 (`5f7ff0a`).
- Spec 000 aponta para o catálogo em vez de listar as RN (`3730790`).
- Glossário: conta, resposta e valor; "participante" proibido no produto (`1f6b0fb`).
- Últimas perguntas de regras: limites e neutralização de CSV (`600c854`).
- Matriz de rastreabilidade: 46 critérios de aceite, todos "Sem teste" por não haver código nem plano (`d59f71a`).
- 7 critérios novos na spec 000 (sair da conta e sessão, reordenar, pausar inválido, encerrar, exportar a qualquer momento) (`182184e`); depois, o RF-02 CA-8 (excluir rascunho).
- Revisão (`/revisar`): termos, datas e referências corrigidos (`ed5d4b7`); e-mails, limite de reenvio, CSV com tabulação e retorno de carro, marcador do navegador numa lista à parte e UC-11 (excluir rascunho) decididos (`c3b0d4d`).
- Segunda revisão: 11 achados 🟡; todos tratados: texto corrigido e decisões do dono (limite da RN-05 por pesquisa, listas só com o dia, UC-01 E7 e RF-01 CA-9 do limite de reenvio, RN-25 de texto simples com RF-02 CA-9 a CA-11, spec com as mudanças aprovadas).
- Terceira revisão: 6 achados 🟡 tratados (UC-08 com a RN-22, definição de Conta, limite de reenvio para todo e-mail existente, RN-25 estendida ao texto do Respondente com definição de link e RF-04 CA-8). O dono dispensou uma nova rodada de `/revisar` antes do merge, em 2026-12-06.
- Vídeo para o respondente assistir: fora do MVP (spec, "Fora de escopo", e roadmap); o Pesquisador o compartilha por fora.

## Em andamento
Nada pela metade. As edições de docs estão todas commitadas.

## Próximo passo
O PR #32 foi mergeado com CI verde e a ordem do dono no chat (CLAUDE.md §6). Depois, escrever
`requisitos-nao-funcionais.md` (depende de metas que precisam da stack: vale decidir a stack antes, em ADR). Os CT (`/casos-de-teste`) nascem só depois do plano de cada feature.

## Decisões
- Sem ADR novo. Decisões do dono, todas em 2026-12-06 e registradas nas RN:
  - Versão publicada congelada; mudar gera nova versão; resultado por versão e visão combinada de seções idênticas no MVP (RN-10 a RN-12).
  - Pausar e retomar como estado próprio (RN-17).
  - Itens obrigatórios, exceto onde o método permitir (RN-20); mensagem final em texto simples (RN-21).
  - Resultados e exportação a qualquer momento; CSV de valores brutos, por versão (RN-22 a RN-24).
  - Excluir rascunho com confirmação; o da V1 de uma pesquisa nunca publicada exclui a pesquisa inteira (UC-11). O bloqueio por tentativas não envia e-mail (RN-14).
- Valores iniciais (24 h, 10 caracteres, 5 tentativas e 15 min, 7 dias, 10 seções, 1 por minuto e 5 por hora) são recomendações aceitas; a spec de cada feature os confirma.

## Problemas
- Dependem do dono, método a método: campos adaptáveis e itens opcionais (RN-04, RN-20), texto do aviso da RN-08 e se vale para outros métodos, aviso "instrumento modificado" no modo editável futuro.
- A licença do TFA e do SUS ainda não foi conferida; bloqueia a feature 2.
- Retenção e exclusão de dados (LGPD, inclui a dúvida da RN-10): a skill `lgpd` ainda não existe.
- Dependem da stack: metas de desempenho, volume e acessibilidade; envio de e-mail vira ADR.
- Adiadas ou fora do MVP: fluxo de coleta (glossário), anonimato com ligação de respostas, etapa final de entrega (seção 4.2 do guia).
- UC-01 E4 e E6 seguem como "proposta minha".
- Perguntas abertas: a próxima versão depois de excluir um rascunho V2 recebe V2 ou V3 (UC-11)? Vale limitar o bloqueio por origem da tentativa (RN-15)?
- Os UC-04 e UC-08 ainda dizem "pesquisa" em alguns pontos onde cabe "versão"; fica para uma passada de `/glossario conferir`.
- Nenhum ERR novo e nenhum bloqueio de hook registrado hoje.

## Estado da verificação
`scripts/verify.sh test` em 2026-12-06 14:15:
- Resultado: passou (testes dos scripts ok; nenhuma stack detectada, então nenhum teste de código rodou).
- Dívidas abertas: ver docs/DEBT.md
