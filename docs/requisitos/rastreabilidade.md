---
titulo: Rastreabilidade
proposito: Mostrar, para cada critério de aceite, a regra, o caso de uso, o código e o teste que o sustentam, e onde o fio está quebrado
status: rascunho
atualizado: 2026-12-06
mantido-por: /rastreabilidade
relacionados: [../specs/000-visao-mvp.md, regras-de-negocio.md, casos-de-uso/README.md, README.md]
---

# Rastreabilidade

Uma linha por critério de aceite (CA). "Coberto" só vale com o teste real apontado e conferido no disco; "—" quer dizer que a
fonte ainda não existe (nada foi preenchido por dedução). Esta matriz diz se o teste **existe**, não se ele **passa**:
para isso, `scripts/verify.sh test`.

Situação em 2026-12-06: não há código, plano de feature, CT nem teste de produto (nenhuma stack detectada pelo
`scripts/verify.sh test`). Por isso toda linha está "Sem teste". Os testes dos scripts e hooks (`scripts/tests/*.test.sh`)
ficam fora desta matriz: ver [testes-dos-hooks](../help/ferramentas/testes-dos-hooks.md).

## Visão do MVP (docs/specs/000-visao-mvp.md)

| RF/CA | RN | UC | Classe / rota | CT | Teste automatizado | Situação |
|---|---|---|---|---|---|---|
| RF-01/CA-1 | RN-02 | UC-02 | — | — | — | Sem teste |
| RF-01/CA-2 | RN-14 | UC-01, UC-02 | — | — | — | Sem teste |
| RF-01/CA-3 | RN-02 | UC-03, UC-04, UC-06, UC-07, UC-08, UC-09, UC-10, UC-11 | — | — | — | Sem teste |
| RF-01/CA-4 | RN-09 | UC-01, UC-02 | — | — | — | Sem teste |
| RF-01/CA-5 | RN-13 | UC-01 | — | — | — | Sem teste |
| RF-01/CA-6 | RN-15 | UC-02 | — | — | — | Sem teste |
| RF-01/CA-7 | RN-16 | UC-02 | — | — | — | Sem teste |
| RF-01/CA-8 | RN-16 | UC-02 | — | — | — | Sem teste |
| RF-01/CA-9 | RN-09, RN-14 | UC-01 | — | — | — | Sem teste |
| RF-02/CA-1 | RN-03, RN-04 | UC-03 | — | — | — | Sem teste |
| RF-02/CA-2 | RN-04 | UC-03 | — | — | — | Sem teste |
| RF-02/CA-3 | RN-07 | UC-04 | — | — | — | Sem teste |
| RF-02/CA-4 | RN-10 | UC-03, UC-11 | — | — | — | Sem teste |
| RF-02/CA-5 | RN-11 | UC-09 | — | — | — | Sem teste |
| RF-02/CA-6 | RN-18, RN-19 | UC-03 | — | — | — | Sem teste |
| RF-02/CA-7 | RN-19, RN-10 | UC-03 | — | — | — | Sem teste |
| RF-02/CA-8 | RN-10 | UC-11 | — | — | — | Sem teste |
| RF-02/CA-9 | RN-25 | UC-03 | — | — | — | Sem teste |
| RF-02/CA-10 | RN-21 | UC-03 | — | — | — | Sem teste |
| RF-02/CA-11 | RN-25 | UC-05 | — | — | — | Sem teste |
| RF-03/CA-1 | RN-01 | UC-05 | — | — | — | Sem teste |
| RF-03/CA-2 | RN-06 | UC-05 | — | — | — | Sem teste |
| RF-03/CA-3 | RN-05 | UC-05 | — | — | — | Sem teste |
| RF-03/CA-4 | RN-11 | UC-04, UC-08 | — | — | — | Sem teste |
| RF-03/CA-5 | RN-17 | UC-05, UC-10 | — | — | — | Sem teste |
| RF-03/CA-6 | RN-20 | UC-05 | — | — | — | Sem teste |
| RF-03/CA-7 | RN-21 | UC-05 | — | — | — | Sem teste |
| RF-03/CA-8 | RN-17 | UC-10 | — | — | — | Sem teste |
| RF-04/CA-1 | — | UC-06 | — | — | — | Sem teste |
| RF-04/CA-2 | RN-23 | UC-06 | — | — | — | Sem teste |
| RF-04/CA-3 | RN-12 | UC-06 | — | — | — | Sem teste |
| RF-04/CA-4 | RN-12 | UC-06 | — | — | — | Sem teste |
| RF-04/CA-5 | RN-22, RN-23 | UC-06 | — | — | — | Sem teste |
| RF-04/CA-6 | RN-06, RN-22 | UC-08 | — | — | — | Sem teste |
| RF-04/CA-7 | — | UC-08 | — | — | — | Sem teste |
| RF-04/CA-8 | RN-25 | UC-06 | — | — | — | Sem teste |
| RF-05/CA-1 | RN-03 | UC-03, UC-06 | — | — | — | Sem teste |
| RF-06/CA-1 | — | — | — | — | — | Sem teste |
| RF-06/CA-2 | RN-08 | UC-03, UC-05 | — | — | — | Sem teste |
| RF-07/CA-1 | — | UC-07 | — | — | — | Sem teste |
| RF-07/CA-2 | RN-02 | UC-07 | — | — | — | Sem teste |
| RF-07/CA-3 | RN-01 | UC-07 | — | — | — | Sem teste |
| RF-07/CA-4 | RN-24 | UC-07 | — | — | — | Sem teste |
| RF-07/CA-5 | RN-24 | UC-07 | — | — | — | Sem teste |
| RF-07/CA-6 | RN-24 | UC-07 | — | — | — | Sem teste |
| RF-07/CA-7 | RN-22 | UC-07 | — | — | — | Sem teste |

## Requisitos sem teste
Os 46 critérios da tabela acima: nenhum tem CT nem teste previsto. Os CT nascem depois do plano de cada feature
(`/casos-de-teste`).

## Testes sem requisito
Nenhum (não há teste de produto).

## Regras sem implementação
Todas as 25 (RN-01 a RN-25): o campo "Aplicada em" de cada uma está "a preencher na implementação".

## Lacunas de cobertura
Regras ou comportamentos sem critério de aceite na spec 000 (a spec é do dono; esta matriz só aponta):
- **RF-06/CA-1:** critério de método (fichas), sem UC nem RN ligados; registrado com "—".
- **RN-09:** link de 24 horas e invalidação pelo novo link.
- **RN-13:** recusa de senha comum (o RF-01 CA-5 cobre só a senha com menos de 10 caracteres).
- **RN-18:** título com mais de 120 caracteres e descrição com mais de 1.000 (o RF-02 CA-6 cobre só título vazio).
- **RN-20:** item opcional onde o método permite (o RF-03 CA-6 cobre só o obrigatório em branco).

Fechadas em 2026-12-06, com os CA RF-01/CA-7 e CA-8 (RN-16), RF-01/CA-9 (limite de reenvio), RF-02/CA-7 (RN-19), RF-02/CA-8 (UC-11), RF-02/CA-9 a CA-11 (RN-21, RN-25), RF-03/CA-8 (UC-10), RF-04/CA-6 e CA-7
(encerrar), RF-04/CA-8 (RN-25) e RF-07/CA-7 (RN-22).
