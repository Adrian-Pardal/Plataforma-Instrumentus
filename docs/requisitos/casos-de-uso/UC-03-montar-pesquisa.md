---
titulo: UC-03 — Montar pesquisa
proposito: Descrever como o Pesquisador cria uma pesquisa com seções a partir de modelos de métodos
status: rascunho
atualizado: 2026-12-06
mantido-por: /casos-de-uso
relacionados: [../../specs/000-visao-mvp.md, ../regras-de-negocio.md, ../../produto/glossario.md, UC-02-entrar-na-conta.md]
---

# UC-03 — Montar pesquisa
- **Ator principal:** Pesquisador
- **Outros atores:** nenhum
- **Objetivo:** montar uma pesquisa com uma ou mais seções, cada uma a partir do modelo de um método.
- **Origem:** [spec 000](../../specs/000-visao-mvp.md), RF-02 e RF-05; resposta do dono (perguntas 2 e 4)
- **Pré-condições:** o Pesquisador entrou na plataforma (UC-02).
- **Pós-condições (sucesso):** existe uma pesquisa do Pesquisador, ainda não publicada, com as seções escolhidas, cada uma com os itens e o cálculo do seu método.
- **Pós-condições (falha):** a pesquisa não fica com seção incompleta ou fora das regras do método.

## Fluxo principal
1. O Pesquisador cria uma pesquisa nova, informando o título e, se quiser, a descrição (RN-18) e a mensagem final (RN-21).
2. Escolhe o modelo de um método para uma seção.
3. A plataforma adiciona a seção com os itens e o cálculo do método (RF-02 CA-1) e, se os itens forem uma tradução sem validação, mostra o aviso (RN-08).
4. O Pesquisador adapta os campos que o método permite, inclusive marcar itens como opcionais onde a ficha permitir (RN-04, RN-20).
5. O Pesquisador repete os passos 2 a 4 para cada outra seção que quiser, mesmo de métodos diferentes (RN-03).
6. A plataforma guarda a pesquisa como ainda não publicada.

## Fluxos alternativos
- **4a.** O Pesquisador não adapta nada → a seção fica com o modelo como está → segue para o passo 5.
- **5a.** O Pesquisador reordena as seções do rascunho → a plataforma guarda a nova ordem (RN-19).

## Exceções
- **E1 (passo 4).** O Pesquisador tenta alterar algo que o método não permite (itens, escala, cálculo) → a alteração é recusada e a seção segue como estava (RF-02 CA-2, RN-04).
- **E2 (qualquer passo).** O Pesquisador tenta mexer numa pesquisa de outro Pesquisador → acesso negado (RN-02).
- **E3 (passo 4).** O valor de um campo adaptável é vazio ou passa do limite do campo → o valor é recusado com o motivo e a seção segue como estava (RN-04).
- **E4 (passo 6).** A plataforma falha ao guardar → nenhuma seção parcial é guardada, o Pesquisador é informado e pode tentar de novo. *(proposta minha)*
- **E5 (qualquer passo).** A versão já está publicada → a alteração é recusada; o Pesquisador pode criar uma nova versão (RN-10, RN-11).
- **E6 (passo 2).** A pesquisa já tem 10 seções → a 11ª é recusada (RN-19). O título vazio ou com mais de 120 caracteres também é recusado (passo 1, RN-18). A mensagem final com mais de 500 caracteres também é recusada (RN-21).
- **E7 (passos 1 e 4).** O texto de título, descrição, campo adaptável ou mensagem final tem link → a alteração é recusada com o motivo (RN-25).

## Regras de negócio envolvidas
- RN-02 — Acesso só às próprias pesquisas (E2)
- RN-03 — Seção calcula só pelo seu método (passo 5)
- RN-04 — Adaptação limitada do modelo (passo 4 e E1)
- RN-08 — Instrumento traduzido sem validação é sinalizado (passo 3)
- RN-10 — Versão publicada não se edita nem se exclui (E5)
- RN-11 — Editar uma pesquisa publicada gera nova versão (E5)
- RN-18 — Pesquisa tem título e descrição (passo 1 e E6)
- RN-19 — Até 10 seções por versão (5a e E6)
- RN-20 — Itens obrigatórios, exceto onde o método permitir (passo 4)
- RN-21 — Mensagem final da pesquisa (passo 1 e E6)
- RN-25 — Texto do Pesquisador é texto simples (E7)

## Inclui / estende
- Nenhum.

## Perguntas em aberto
- [x] Dados próprios: título obrigatório e descrição opcional (RN-18).
- [x] Remover ou editar seções: antes de publicar pode; depois de publicada, só por nova versão (RN-10, RN-11).
- [x] Reordenar as seções antes de publicar: pode (RN-19).
- [x] Limite de seções: 10 por versão (RN-19).
- [x] **E3:** campo vazio ou acima do limite é recusado com o motivo (decidido em 2026-12-06). O limite de cada campo vem do método.
- [ ] Quais campos cada método permite adaptar? (decisão por método, já na spec 000)
