---
titulo: UC-04 — Publicar pesquisa
proposito: Descrever como o Pesquisador publica uma pesquisa e obtém o link público
status: rascunho
atualizado: 2026-12-06
mantido-por: /casos-de-uso
relacionados: [../../specs/000-visao-mvp.md, ../regras-de-negocio.md, ../../produto/glossario.md, UC-03-montar-pesquisa.md]
---

# UC-04 — Publicar pesquisa
- **Ator principal:** Pesquisador
- **Outros atores:** nenhum
- **Objetivo:** abrir a pesquisa para respostas e obter o link público para compartilhar.
- **Origem:** [spec 000](../../specs/000-visao-mvp.md), RF-02 CA-3 e RF-03
- **Pré-condições:** o Pesquisador entrou (UC-02) e tem uma versão montada (UC-03) que ainda não foi publicada nem encerrada.
- **Pós-condições (sucesso):** a pesquisa está publicada e aceita respostas (RN-06); existe um link público que o Pesquisador pode compartilhar.
- **Pós-condições (falha):** a pesquisa continua não publicada e não aceita respostas.

## Fluxo principal
1. O Pesquisador pede para publicar uma das suas pesquisas.
2. A plataforma confere que a pesquisa tem pelo menos uma seção (RN-07).
3. A plataforma publica a pesquisa e gera o link público.
4. A plataforma mostra o link ao Pesquisador, que o compartilha com os respondentes.

## Fluxos alternativos
- **3a.** A pesquisa já tinha uma versão publicada (esta é uma nova versão) → a plataforma encerra a versão anterior, o link continua o mesmo e passa a mostrar a nova versão (RN-11).

## Exceções
- **E1 (passo 2).** A pesquisa não tem nenhuma seção → a publicação é recusada e a pesquisa continua não publicada (RF-02 CA-3, RN-07).
- **E2 (passo 1).** A versão já está publicada → a publicação é recusada com o aviso "já está publicada", mostrando o link que já existe; nada muda.
- **E3 (passo 1).** A versão já está encerrada → a publicação é recusada; para voltar a coletar, o Pesquisador cria uma nova versão (UC-09, RN-11).
- **E4 (passo 1).** A pesquisa é de outro Pesquisador → acesso negado (RN-02).
- **E5 (passo 3).** A plataforma falha ao publicar → a pesquisa continua não publicada, o Pesquisador é informado e pode tentar de novo. *(proposta minha)*
- **E6 (passo 1).** A versão está pausada → a publicação é recusada; para voltar a coletar, o Pesquisador a retoma (UC-10, RN-17).

## Regras de negócio envolvidas
- RN-02 — Acesso só às próprias pesquisas (E4)
- RN-06 — Só pesquisa publicada recebe respostas (passo 3)
- RN-07 — Pesquisa sem seção não se publica (passo 2 e E1)
- RN-11 — Editar uma pesquisa publicada gera nova versão (3a)
- RN-17 — Pausar e retomar uma versão publicada (E6)

## Inclui / estende
- Nenhum.

## Perguntas em aberto
- [x] **E2:** recusa com aviso e mostra o link existente (decidido em 2026-12-06).
- [x] **E3:** a mesma versão não se reabre; cria-se uma nova a partir dela (UC-09, RN-11).
- [x] Despublicar sem encerrar: não se despublica; pausa-se e retoma-se (UC-10, RN-17) ou encerra-se (UC-08).
