---
titulo: UC-08 — Encerrar pesquisa
proposito: Descrever como o Pesquisador encerra a coleta de uma pesquisa
status: rascunho
atualizado: 2026-12-06
mantido-por: /casos-de-uso
relacionados: [../../specs/000-visao-mvp.md, ../regras-de-negocio.md, ../../produto/glossario.md, UC-04-publicar-pesquisa.md]
---

# UC-08 — Encerrar pesquisa
- **Ator principal:** Pesquisador
- **Outros atores:** nenhum
- **Objetivo:** parar de receber respostas numa pesquisa publicada.
- **Origem:** [spec 000](../../specs/000-visao-mvp.md), RF-04 (encerramento) e RF-03 CA-2
- **Pré-condições:** o Pesquisador entrou (UC-02) e tem uma pesquisa sua publicada (UC-04) ou pausada (UC-10).
- **Pós-condições (sucesso):** a pesquisa está encerrada e não aceita novas respostas (RN-06). Os resultados (UC-06) e a exportação (UC-07) continuam disponíveis (RN-22).
- **Pós-condições (falha):** a pesquisa continua como estava.

## Fluxo principal
1. O Pesquisador pede para encerrar uma das suas pesquisas publicadas.
2. A plataforma confere que a pesquisa é do Pesquisador e está publicada ou pausada (RN-17).
3. A plataforma encerra a pesquisa.
4. A plataforma informa que a pesquisa foi encerrada.

## Fluxos alternativos
- **3a.** Uma nova versão é publicada (UC-04, 3a) → a plataforma encerra a versão anterior sem o Pesquisador pedir (RN-11).

## Exceções
- **E1 (passo 2).** A versão não está publicada (é rascunho) → o encerramento é recusado com o aviso "ainda não foi publicada"; nada muda.
- **E2 (passo 2).** A versão já está encerrada → o encerramento é recusado com o aviso "já está encerrada"; nada muda.
- **E3 (passo 2).** A pesquisa é de outro Pesquisador → acesso negado (RN-02).
- **E4 (passo 3).** A plataforma falha ao encerrar → a pesquisa continua publicada, o Pesquisador é informado e pode tentar de novo. *(proposta minha)*

## Regras de negócio envolvidas
- RN-02 — Acesso só às próprias pesquisas (E3)
- RN-06 — Só pesquisa publicada recebe respostas (passo 3)
- RN-11 — Editar uma pesquisa publicada gera nova versão (3a)
- RN-17 — Pausar e retomar uma versão publicada (passo 2)
- RN-22 — Resultados e exportação a qualquer momento (pós-condição)

## Inclui / estende
- Nenhum.

## Perguntas em aberto
- [x] Depois de encerrada, o Pesquisador continua vendo resultados (UC-06) e exportando respostas (UC-07): sim (RN-22).
- [x] O encerramento não se desfaz; para voltar a coletar, cria-se nova versão (UC-09, RN-11).
- [x] **E1 e E2:** recusa com aviso, nada muda (decidido em 2026-12-06).
