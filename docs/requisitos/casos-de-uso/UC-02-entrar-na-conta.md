---
titulo: UC-02 — Entrar na conta
proposito: Descrever como o Pesquisador entra na plataforma e vê as suas pesquisas
status: rascunho
atualizado: 2026-12-06
mantido-por: /casos-de-uso
relacionados: [../../specs/000-visao-mvp.md, ../regras-de-negocio.md, ../../produto/glossario.md, UC-01-cadastrar-se.md]
---

# UC-02 — Entrar na conta
- **Ator principal:** Pesquisador
- **Outros atores:** nenhum
- **Objetivo:** acessar a plataforma com a sua conta para trabalhar nas suas pesquisas.
- **Origem:** [spec 000](../../specs/000-visao-mvp.md), RF-01 (CA-1, CA-2)
- **Pré-condições:** o Pesquisador tem conta com e-mail confirmado (UC-01) e ainda não entrou.
- **Pós-condições (sucesso):** o Pesquisador está dentro da plataforma e vê a lista só das suas pesquisas.
- **Pós-condições (falha):** o Pesquisador não entra e nada muda.

## Fluxo principal
1. O Pesquisador informa o seu e-mail e a sua senha.
2. A plataforma confere os dados.
3. A plataforma reconhece o Pesquisador e mostra a lista das pesquisas dele.

## Fluxos alternativos
- **S1.** O Pesquisador pede para sair da conta → a sessão termina e ele volta à tela de entrar (RN-16).
- "Esqueci a senha" é a feature 1a do roadmap; vira UC próprio quando tiver spec.

## Exceções
- **E1 (passo 2).** E-mail ou senha incorretos, inclusive e-mail sem conta → o Pesquisador não entra, e a mensagem é a mesma nos dois casos, sem revelar se o e-mail existe (RF-01 CA-2).
- **E2 (passo 2).** 5 tentativas seguidas erradas com o mesmo e-mail → a entrada com esse e-mail fica bloqueada por 15 minutos, com mensagem neutra, tenha o e-mail conta ou não (RN-15, RN-14).
- **E3 (passo 2).** A plataforma falha ao conferir os dados → o Pesquisador é informado e pode tentar de novo. *(proposta minha: confirme)*
- **E4 (passo 2).** O e-mail da conta ainda não foi confirmado → o Pesquisador não entra (RN-09) e vê a mesma mensagem da E1, sem revelar que a conta existe (RN-14).
- **E5 (qualquer momento).** O Pesquisador volta depois de 7 dias sem usar a plataforma → a sessão expirou e ele volta à tela de entrar (RF-01 CA-8, RN-16).

## Regras de negócio envolvidas
- RN-02 — Acesso só às próprias pesquisas (passo 3)
- RN-09 — Só entra na conta quem confirmou o e-mail (E4)
- RN-14 — A plataforma não revela quem tem conta (E1, E2 e E4)
- RN-15 — Bloqueio temporário após tentativas erradas (E2)
- RN-16 — Sessão de 7 dias e saída da conta (S1 e E5)

## Inclui / estende
- Nenhum.

## Perguntas em aberto
- [x] **E2:** 5 tentativas erradas bloqueiam por 15 minutos (RN-15).
- [x] **E4:** resposta neutra, sem revelar a conta (RN-14).
- [x] **Duração:** 7 dias de inatividade, e "sair da conta" existe (RN-16).
- [x] **Glossário:** "conta" está definida no [glossário](../../produto/glossario.md) (2026-12-06).
