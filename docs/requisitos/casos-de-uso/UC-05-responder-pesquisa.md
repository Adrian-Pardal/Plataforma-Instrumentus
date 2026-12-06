---
titulo: UC-05 — Responder pesquisa
proposito: Descrever como o Respondente responde uma pesquisa pelo link público, sem se identificar
status: rascunho
atualizado: 2026-12-06
mantido-por: /casos-de-uso
relacionados: [../../specs/000-visao-mvp.md, ../regras-de-negocio.md, ../../produto/glossario.md, UC-04-publicar-pesquisa.md]
---

# UC-05 — Responder pesquisa
- **Ator principal:** Respondente
- **Outros atores:** nenhum
- **Objetivo:** enviar as suas respostas a uma pesquisa, sem se identificar.
- **Origem:** [spec 000](../../specs/000-visao-mvp.md), RF-03; resposta do dono (perguntas 8 e 9)
- **Pré-condições:** o Respondente recebeu o link público de uma pesquisa.
- **Pós-condições (sucesso):** a resposta está guardada sem dado que identifique o Respondente (RN-01), e a pesquisa conta como respondida por aquele navegador (RN-05).
- **Pós-condições (falha):** nenhuma resposta é guardada.

## Fluxo principal
1. O Respondente abre o link público.
2. A plataforma confere que a pesquisa está publicada, nem pausada nem encerrada (RN-06) e que aquele navegador ainda não respondeu (RN-05).
3. A plataforma mostra as seções da pesquisa como texto simples (RN-25), em celular ou computador, com o aviso de tradução não validada quando houver (RN-08).
4. O Respondente responde os itens obrigatórios de cada seção e, se quiser, os opcionais, sem se identificar (RN-20).
5. O Respondente envia as respostas.
6. A plataforma guarda a resposta sem dado que o identifique (RN-01), registra à parte que aquele navegador respondeu (RN-05) e informa que a resposta foi enviada, mostrando a mensagem final da pesquisa (RN-21).

## Fluxos alternativos
- Não há "salvar e continuar depois": nada é guardado até o envio.

## Exceções
- **E1 (passo 2).** A versão não está publicada, está pausada ou já foi encerrada → o Respondente não consegue responder; se estiver pausada, vê o aviso de indisponível (RF-03 CA-2, RN-06, RN-17).
- **E2 (passo 2).** Aquele navegador já respondeu a pesquisa (em qualquer versão) → a plataforma avisa e não conta nova resposta (RF-03 CA-3, RN-05).
- **E3 (passo 5).** O Respondente envia duas vezes quase ao mesmo tempo → só o primeiro envio conta (RN-05).
- **E4 (passo 5).** A versão é pausada ou encerrada enquanto o Respondente responde → o envio é recusado com o aviso correspondente e nada é guardado (RN-06).
- **E5 (passo 5).** Item obrigatório em branco ou valor fora da escala → o envio é recusado e a tela indica os itens a corrigir (RN-20).
- **E6 (passo 6).** A plataforma falha ao guardar → nenhuma resposta fica guardada, o Respondente é informado e pode tentar de novo. *(proposta minha)*

## Regras de negócio envolvidas
- RN-01 — Resposta anônima (passos 4 e 6)
- RN-05 — Limite leve de respostas por navegador (passo 2, E2 e E3)
- RN-06 — Só pesquisa publicada recebe respostas (passo 2, E1 e E4)
- RN-08 — Instrumento traduzido sem validação é sinalizado (passo 3)
- RN-17 — Pausar e retomar uma versão publicada (E1)
- RN-20 — Itens obrigatórios, exceto onde o método permitir (passo 4 e E5)
- RN-21 — Mensagem final da pesquisa (passo 6)
- RN-25 — Texto do Pesquisador é texto simples (passo 3)

## Inclui / estende
- Nenhum.

## Perguntas em aberto
- [x] **E4:** o envio feito depois de pausar ou encerrar é recusado (RN-06).
- [x] **E5:** todos os itens são obrigatórios, exceto onde o método permitir (RN-20).
- [x] Salvar e continuar depois: não existe; envia de uma vez (decidido em 2026-12-06).
- [x] O que o Respondente vê depois de enviar: a mensagem final do Pesquisador ou o agradecimento padrão (RN-21).
- [x] **E4:** o Respondente perde o que digitou quando o envio é recusado; aceitável no MVP: a tela avisa e não preserva o preenchimento (decidido em 2026-12-06).
