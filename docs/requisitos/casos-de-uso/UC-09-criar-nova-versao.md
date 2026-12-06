---
titulo: UC-09 — Criar nova versão da pesquisa
proposito: Descrever como o Pesquisador cria uma nova versão editável de uma pesquisa já publicada
status: rascunho
atualizado: 2026-12-06
mantido-por: /casos-de-uso
relacionados: [../../specs/000-visao-mvp.md, ../regras-de-negocio.md, ../../produto/glossario.md, UC-03-montar-pesquisa.md, UC-04-publicar-pesquisa.md]
---

# UC-09 — Criar nova versão da pesquisa
- **Ator principal:** Pesquisador
- **Outros atores:** nenhum
- **Objetivo:** mudar uma pesquisa publicada sem perder as respostas já coletadas.
- **Origem:** resposta do dono em 2026-12-06 (novas versões); RN-10, RN-11
- **Pré-condições:** o Pesquisador entrou (UC-02) e tem uma pesquisa com uma versão publicada (UC-04), pausada (UC-10) ou encerrada (UC-08).
- **Pós-condições (sucesso):** existe uma nova versão da pesquisa, ainda não publicada e editável, que começou como cópia da versão anterior. A versão anterior e as suas respostas ficam como estavam (RN-10, RN-11).
- **Pós-condições (falha):** nenhuma versão nova é criada e a pesquisa continua como estava.

## Fluxo principal
1. O Pesquisador pede para criar uma nova versão de uma das suas pesquisas.
2. A plataforma confere que a pesquisa é do Pesquisador e que não tem rascunho de nova versão.
3. A plataforma cria a nova versão como cópia da versão mais recente, ainda não publicada.
4. A plataforma informa que a nova versão foi criada. O Pesquisador a edita como no UC-03 e a publica como no UC-04 (fluxo 3a).

## Fluxos alternativos
- Nenhum decidido.

## Exceções
- **E1 (passo 2).** A pesquisa é de outro Pesquisador → acesso negado (RN-02).
- **E2 (passo 2).** A pesquisa não tem versão publicada, pausada nem encerrada → ainda é só rascunho; o Pesquisador a edita diretamente (RN-10).
- **E3 (passo 2).** Já existe um rascunho de nova versão → a criação é recusada e o Pesquisador continua o rascunho existente (RN-11).
- **E5 (passo 3).** A plataforma falha ao criar → nenhuma versão parcial é guardada, o Pesquisador é informado e pode tentar de novo. *(proposta minha)*

## Regras de negócio envolvidas
- RN-02 — Acesso só às próprias pesquisas (E1)
- RN-10 — Versão publicada não se edita nem se exclui (passo 3)
- RN-11 — Editar uma pesquisa publicada gera nova versão (passos 2 a 4)

## Inclui / estende
- Nenhum. A edição reaproveita o fluxo do UC-03 e a publicação, o do UC-04, mas a spec não decide nenhuma relação formal.

## Perguntas em aberto
- [x] **E3:** um rascunho por vez, mesmo com a atual coletando (RN-11).
- [x] Criar a partir de uma versão encerrada vale (RN-11); por isso a antiga E4 deixou de existir.
- [x] Identificação das versões: número automático V1, V2... (RN-11).
- [x] Descartar um rascunho: vale, pois a RN-10 permite excluir versão ainda não publicada (ver UC-11).
