---
titulo: UC-11 — Excluir versão em rascunho
proposito: Descrever como o Pesquisador exclui uma versão que ainda não foi publicada
status: rascunho
atualizado: 2026-12-06
mantido-por: /casos-de-uso
relacionados: [../../specs/000-visao-mvp.md, ../regras-de-negocio.md, ../../produto/glossario.md, UC-03-montar-pesquisa.md, UC-09-criar-nova-versao.md]
---

# UC-11 — Excluir versão em rascunho
- **Ator principal:** Pesquisador
- **Outros atores:** nenhum
- **Objetivo:** descartar uma versão que ainda não foi publicada (por exemplo, uma V2 criada por engano).
- **Origem:** [spec 000](../../specs/000-visao-mvp.md), RF-02 CA-8; resposta do dono em 2026-12-06 (excluir rascunho); RN-10
- **Pré-condições:** o Pesquisador entrou (UC-02) e tem uma pesquisa sua com uma versão em rascunho.
- **Pós-condições (sucesso):** o rascunho foi excluído. Se era a única versão de uma pesquisa nunca publicada, a pesquisa inteira foi excluída. As versões publicadas, pausadas ou encerradas e as suas respostas ficam intactas (RN-10).
- **Pós-condições (falha):** nada é excluído.

## Fluxo principal
1. O Pesquisador pede para excluir o rascunho de uma das suas pesquisas.
2. A plataforma confere que a pesquisa é do Pesquisador e que a versão é um rascunho (RN-10).
3. A plataforma pede confirmação, avisando o que será excluído (só o rascunho, ou a pesquisa inteira se ele for a única versão).
4. O Pesquisador confirma.
5. A plataforma exclui o rascunho; se ele era a única versão de uma pesquisa nunca publicada, exclui a pesquisa inteira.
6. A plataforma informa que a exclusão foi feita.

## Fluxos alternativos
- **4a.** O Pesquisador cancela → nada é excluído.

## Exceções
- **E1 (passo 2).** A pesquisa é de outro Pesquisador → acesso negado (RN-02).
- **E2 (passo 2).** A versão está publicada, pausada ou encerrada → a exclusão é recusada; nada muda (RN-10).
- **E3 (passo 5).** A plataforma falha ao excluir → nada é excluído, o Pesquisador é informado e pode tentar de novo. *(proposta minha)*

## Regras de negócio envolvidas
- RN-02 — Acesso só às próprias pesquisas (E1)
- RN-10 — Versão publicada não se edita nem se exclui (passo 2 e E2)

## Inclui / estende
- Nenhum.

## Perguntas em aberto
- [x] Excluir o rascunho da V1 de uma pesquisa nunca publicada exclui a pesquisa inteira, com confirmação (decidido em 2026-12-06).
- [ ] Depois de excluir um rascunho V2, a próxima versão criada recebe V2 de novo ou V3?
