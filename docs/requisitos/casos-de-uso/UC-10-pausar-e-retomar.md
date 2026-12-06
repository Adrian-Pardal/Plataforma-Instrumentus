---
titulo: UC-10 — Pausar e retomar pesquisa
proposito: Descrever como o Pesquisador pausa e retoma a coleta de uma versão publicada, sem encerrá-la
status: rascunho
atualizado: 2026-12-06
mantido-por: /casos-de-uso
relacionados: [../../specs/000-visao-mvp.md, ../regras-de-negocio.md, ../../produto/glossario.md, UC-04-publicar-pesquisa.md, UC-08-encerrar-pesquisa.md]
---

# UC-10 — Pausar e retomar pesquisa
- **Ator principal:** Pesquisador
- **Outros atores:** nenhum
- **Objetivo:** parar a coleta por um tempo e voltar a ela depois, sem perder o link nem as respostas.
- **Origem:** resposta do dono em 2026-12-06 (despublicar sem encerrar); RN-17
- **Pré-condições:** o Pesquisador entrou (UC-02) e tem uma pesquisa com uma versão publicada (UC-04), para pausar, ou pausada, para retomar.
- **Pós-condições (sucesso):** ao pausar, a versão não aceita respostas e o link mostra o aviso de indisponível; ao retomar, a versão volta a aceitar respostas pelo mesmo link. As respostas já coletadas ficam intactas (RN-17).
- **Pós-condições (falha):** a versão continua como estava.

## Fluxo principal
1. O Pesquisador pede para pausar uma das suas pesquisas publicadas.
2. A plataforma confere que a pesquisa é do Pesquisador e que a versão está publicada.
3. A plataforma pausa a versão; o link passa a mostrar "esta pesquisa está temporariamente indisponível" (RN-06, RN-17).
4. A plataforma informa que a versão foi pausada.

## Fluxos alternativos
- **R1.** O Pesquisador pede para retomar uma versão pausada → a plataforma confere que é dele e que a versão está pausada, devolve a versão a publicada com o mesmo link e informa (RN-17).

## Exceções
- **E1 (passo 2).** A pesquisa é de outro Pesquisador → acesso negado (RN-02).
- **E2 (passo 2).** A versão não está publicada (é rascunho ou está encerrada) → a pausa é recusada com aviso; nada muda (RN-17).
- **E3 (passo 2).** A versão já está pausada → a pausa é recusada com o aviso "já está pausada"; nada muda. *(proposta minha, no mesmo padrão do UC-04 E2)*
- **E4 (R1).** A versão não está pausada → a retomada é recusada com aviso; nada muda (RN-17).
- **E5 (passo 3 e R1).** A plataforma falha ao pausar ou retomar → a versão continua como estava, o Pesquisador é informado e pode tentar de novo. *(proposta minha)*

## Regras de negócio envolvidas
- RN-02 — Acesso só às próprias pesquisas (E1)
- RN-06 — Só pesquisa publicada recebe respostas (passo 3)
- RN-10 — Versão publicada não se edita nem se exclui (a versão pausada continua congelada)
- RN-17 — Pausar e retomar uma versão publicada (todo o caso)

## Inclui / estende
- Nenhum.

## Perguntas em aberto
- Nenhuma por enquanto.
