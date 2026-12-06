---
titulo: UC-07 — Exportar respostas
proposito: Descrever como o Pesquisador baixa as respostas de uma pesquisa em planilha, sem dado que identifique o respondente
status: rascunho
atualizado: 2026-12-06
mantido-por: /casos-de-uso
relacionados: [../../specs/000-visao-mvp.md, ../regras-de-negocio.md, ../../produto/glossario.md, UC-06-ver-resultados.md]
---

# UC-07 — Exportar respostas
- **Ator principal:** Pesquisador
- **Outros atores:** nenhum
- **Objetivo:** levar as respostas de uma pesquisa para uma planilha, para analisá-las fora da plataforma.
- **Origem:** [spec 000](../../specs/000-visao-mvp.md), RF-07; resposta do dono (pergunta 7)
- **Pré-condições:** o Pesquisador entrou (UC-02) e tem uma pesquisa sua com respostas.
- **Pós-condições (sucesso):** o Pesquisador tem um arquivo em planilha com todas as respostas da pesquisa, sem dado que identifique os Respondentes (RN-01). Nenhum dado da plataforma foi alterado.
- **Pós-condições (falha):** nenhum arquivo é entregue.

## Fluxo principal
1. O Pesquisador escolhe uma das suas pesquisas e uma versão dela e pede para exportar as respostas.
2. A plataforma reúne todas as respostas da versão, sem dado que identifique os Respondentes (RN-01).
3. A plataforma entrega ao Pesquisador um arquivo CSV com as respostas brutas (RN-24).

## Fluxos alternativos
- Nenhum decidido.

## Exceções
- **E1 (passo 2).** A versão não tem respostas → a plataforma avisa "sem respostas" e não gera arquivo (RN-24).
- **E2 (passo 1).** A pesquisa é de outro Pesquisador → acesso negado (RF-07 CA-2, RN-02).
- **E3 (passo 1).** Quem pede ainda não entrou → precisa entrar antes (UC-02). *(proposta minha)*
- **E4 (passo 3).** A plataforma falha ao gerar o arquivo → o Pesquisador é informado e nenhum arquivo incompleto é entregue. *(proposta minha)*

## Regras de negócio envolvidas
- RN-01 — Resposta anônima (passo 2; RF-07 CA-3)
- RN-02 — Acesso só às próprias pesquisas (passo 1 e E2)
- RN-22 — Resultados e exportação a qualquer momento (passo 1)
- RN-24 — Exportação em CSV com respostas brutas, por versão (passo 3 e E1)

## Inclui / estende
- Nenhum.

## Perguntas em aberto
- [x] **E1:** aviso "sem respostas", sem arquivo (RN-24).
- [x] Formato e conteúdo: CSV com valores brutos, sem escores (RN-24).
- [x] Exportar com a pesquisa aberta: pode, a qualquer momento (RN-22).
- [x] **CSV:** textos que começam com `=`, `+`, `-`, `@`, tabulação ou retorno de carro são neutralizados com um apóstrofo (RN-24, decidido em 2026-12-06).
