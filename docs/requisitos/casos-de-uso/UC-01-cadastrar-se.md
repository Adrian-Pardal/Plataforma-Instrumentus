---
titulo: UC-01 — Cadastrar-se
proposito: Descrever como o Pesquisador cria a sua conta
status: rascunho
atualizado: 2026-12-06
mantido-por: /casos-de-uso
relacionados: [../../specs/000-visao-mvp.md, ../regras-de-negocio.md, ../../produto/glossario.md]
---

# UC-01 — Cadastrar-se
- **Ator principal:** Pesquisador
- **Outros atores:** nenhum
- **Objetivo:** criar uma conta para poder montar e publicar pesquisas.
- **Origem:** [spec 000](../../specs/000-visao-mvp.md), RF-01; resposta do dono (pergunta 6: com conta, e-mail e senha)
- **Pré-condições:** a pessoa ainda não entrou na plataforma.
- **Pós-condições (sucesso):** existe uma conta com o e-mail informado e confirmado, e o Pesquisador pode entrar com ela (UC-02).
- **Pós-condições (falha):** nenhuma conta é criada. Se o link de confirmação não for aberto, a conta existe sem confirmação e não permite entrar (RN-09).

## Fluxo principal
1. O Pesquisador informa o seu e-mail e uma senha.
2. A plataforma confere que o e-mail e a senha são válidos e que o e-mail ainda não tem conta.
3. A plataforma cria a conta.
4. A plataforma envia ao e-mail informado um link de confirmação e avisa o Pesquisador para abri-lo.
5. O Pesquisador abre o link.
6. A plataforma confirma o e-mail, informa que o cadastro foi concluído e leva o Pesquisador à tela de entrar (UC-02).

## Fluxos alternativos
- **5a.** O link expirou (24 horas) ou o e-mail não chegou → o Pesquisador pede um novo link e recebe resposta neutra; o link antigo deixa de valer (RN-09, RN-14).

## Exceções
- **E1 (passo 2).** O e-mail não tem formato válido → o cadastro é recusado e a plataforma indica que o e-mail é inválido; nenhuma conta é criada.
- **E2 (passo 2).** O e-mail já tem conta → nenhuma conta nova é criada e a tela responde de forma neutra (RN-14). Se a conta ainda não foi confirmada, a plataforma reenvia o link e invalida o anterior (RN-09). Se já foi confirmada, o e-mail enviado diz que já existe uma conta.
- **E3 (passo 2).** A senha não atende à RN-13 → o cadastro é recusado e a plataforma diz o que falta.
- **E4 (passo 3).** A plataforma falha ao criar a conta → nenhuma conta parcial fica criada, o Pesquisador é informado e pode tentar de novo. *(proposta minha: confirme)*
- **E5 (passo 5).** O link é inválido ou expirou → o e-mail não é confirmado e a conta continua sem permitir entrar; o Pesquisador segue o fluxo alternativo 5a (RN-09).
- **E6 (passo 4).** A plataforma falha ao enviar o e-mail → o Pesquisador é informado e pode pedir o envio de novo. *(proposta minha: confirme)*
- **E7 (passos 2 e 5a).** O limite de reenvio é ultrapassado (pedido de novo link ou cadastro com e-mail já existente, confirmado ou não; 1 por minuto e 5 por hora, por e-mail digitado) → a tela responde de forma neutra e nenhum e-mail é enviado (RN-09, RN-14).

## Regras de negócio envolvidas
- RN-09 — Só entra na conta quem confirmou o e-mail (passos 4 a 6, 5a, E2 e E7)
- RN-13 — Senha de no mínimo 10 caracteres (E3)
- RN-14 — A plataforma não revela quem tem conta (5a, E2 e E7)
- Se "um e-mail, uma conta" for decidido, vira RN nova pela `/regras-negocio`.

## Inclui / estende
- Nenhum.

## Perguntas em aberto
- [x] **E2:** resposta neutra, sem revelar quem tem conta (RN-14, decidido em 2026-12-06).
- [x] **E3:** mínimo de 10 caracteres e recusa de senhas comuns (RN-13).
- [x] **Passo 6:** depois de confirmar, o Pesquisador vai para a tela de entrar e faz o UC-02 (RN-09).
- [x] **Confirmação do e-mail:** decidido em 2026-11-24 (RN-09).
- [x] **E5 e RN-09:** o link vale 24 horas e o novo link é pedido pelo e-mail (RN-09).
- [x] **E2 e RN-09:** conta não confirmada recebe novo link e o anterior deixa de valer (RN-09).
- [x] **Glossário:** "conta" está definida no [glossário](../../produto/glossario.md) (2026-12-06).
