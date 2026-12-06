---
titulo: Spec 000 — Visão do MVP
proposito: Dizer o que entra no MVP da Instrumentus, o que fica de fora e em quais features ele se divide
status: vigente
atualizado: 2026-12-06
mantido-por: /entrevista-spec
relacionados: [../adr/0004-plataforma-multi-metodo-instrumentus.md, ../metodos/README.md, ../produto/visao.md, ../produto/roadmap.md, ../requisitos/regras-de-negocio.md, ../requisitos/casos-de-uso/README.md]
---

# Spec: Visão do MVP

- **Status:** Aprovada (pelo dono, em 2026-11-24; mudanças de 2026-12-06 aprovadas pelo dono em 2026-12-06)
- **Data:** 2026-11-24
- **Plano:** não se aplica (esta spec orienta as specs das features; não vira código sozinha)

## Problema
Quem faz pesquisa com instrumentos validados monta o questionário e as regras do método à mão (itens, escala,
inversões) e calcula o resultado em planilha. Isso toma tempo e dá erro. O MVP resolve duas dores: **montar o instrumento**
e **calcular o resultado certo de cada método**. (Origem: resposta do dono, pergunta 1, opção A+B.)

## Usuários e papéis
- **Pesquisador** — perfil acadêmico (estudante, pesquisador) e perfil de saúde ou implementação. Tem conta (e-mail e
  senha), monta, publica e encerra suas pesquisas e vê os resultados. NÃO vê pesquisa de outro pesquisador.
- **Respondente** — responde pelo link público, sem se identificar. NÃO vê resultados nem outras respostas.

## Fluxo principal
Passos propostos a partir do CLAUDE.md §1 e da ficha do TFA; o dono corrigiu o 2 e decidiu conta e exportação.
Os passos 3 a 7 foram aprovados pelo dono junto com a spec, em 2026-11-24.
1. O pesquisador se cadastra, confirma o e-mail pelo link recebido e entra com sua conta.
2. Cria uma pesquisa com **uma ou mais seções**; cada seção usa um **modelo padrão** de um método, com a lógica já
   estabelecida. O pesquisador só adapta o que o método permite (modo limitado; ex.: o nome da intervenção no TFA).
3. Publica a pesquisa e recebe um link público.
4. Os respondentes abrem o link e respondem, em celular ou computador, sem se identificar.
5. O pesquisador vê o resultado calculado por cada seção, conforme o método (no TFA, a média por construto).
6. Baixa as respostas em planilha.
7. Encerra a pesquisa.

## Requisitos funcionais
Nível de visão: cada RF corresponde a uma ou mais features do roadmap. Os critérios detalhados ficam na spec de cada
feature.

### RF-01 — Conta do pesquisador
O pesquisador se cadastra, confirma o e-mail por link e entra com e-mail e senha; vê só as pesquisas dele e pode sair da conta.

**Critérios de aceite**
- **CA-1 (sucesso)** — Dado um pesquisador cadastrado, Quando ele entra, Então vê a lista só das suas pesquisas.
- **CA-2 (erro)** — Dado uma senha errada, Quando tenta entrar, Então não entra e a mensagem não revela se o e-mail existe; o mesmo vale para o cadastro com e-mail já existente (RN-14).
- **CA-3 (abuso)** — Dado a pesquisa de outro pesquisador, Quando alguém tenta abri-la ou alterá-la, Então o acesso é negado.
- **CA-4 (erro)** — Dado um cadastro com e-mail ainda não confirmado, Quando tenta entrar, Então não entra (RN-09).
- **CA-5 (erro)** — Dado uma senha com menos de 10 caracteres, Quando o pesquisador se cadastra, Então o cadastro é recusado (RN-13).
- **CA-6 (abuso)** — Dado 5 tentativas erradas seguidas com o mesmo e-mail, Quando tenta entrar de novo, Então a entrada fica bloqueada por 15 minutos, tenha o e-mail conta ou não (RN-15).
- **CA-7 (sucesso)** — Dado um pesquisador dentro da plataforma, Quando pede para sair, Então a sessão termina e ele precisa entrar de novo (RN-16).
- **CA-8 (erro)** — Dado um pesquisador sem usar a plataforma por mais de 7 dias, Quando volta, Então precisa entrar de novo (RN-16).
- **CA-9 (abuso)** — Dado mais de 1 pedido de novo link ou cadastro com e-mail já existente por minuto, ou mais de 5 por hora, com o mesmo e-mail, Quando a pessoa insiste, Então a tela responde de forma neutra e nenhum e-mail é enviado (RN-09, RN-14).

### RF-02 — Montar pesquisa por modelos
O pesquisador cria uma pesquisa com seções; cada seção parte de um modelo padrão do método e aceita só as adaptações
permitidas. Depois de publicada, uma versão não muda; para mudar, o pesquisador cria uma nova versão.

**Critérios de aceite**
- **CA-1 (sucesso)** — Dado um modelo de método, Quando o pesquisador o adiciona como seção, Então os itens e o cálculo são os do método.
- **CA-2 (erro)** — Dado um campo que o método não permite alterar, Quando o pesquisador tenta alterá-lo, Então a alteração é recusada.
- **CA-3 (erro)** — Dado uma pesquisa sem nenhuma seção, Quando tenta publicar, Então a publicação é recusada.
- **CA-4 (erro)** — Dado uma versão já publicada, Quando o pesquisador tenta alterar, adicionar ou remover uma seção, ou excluí-la, Então a ação é recusada (RN-10).
- **CA-5 (sucesso)** — Dado uma pesquisa com versão publicada, pausada ou encerrada, Quando o pesquisador cria uma nova versão, Então ela começa como cópia editável da anterior, e a versão anterior e as suas respostas ficam intactas (RN-11).
- **CA-6 (erro)** — Dado um título vazio ou uma 11ª seção, Quando o pesquisador tenta salvar, Então a ação é recusada (RN-18, RN-19).
- **CA-7 (sucesso)** — Dado uma versão em rascunho com várias seções, Quando o pesquisador as reordena, Então a nova ordem é guardada; numa versão já publicada a reordenação é recusada (RN-19, RN-10).
- **CA-8 (sucesso)** — Dado uma versão em rascunho, Quando o pesquisador a exclui e confirma, Então ela é excluída; se era a única versão de uma pesquisa nunca publicada, a pesquisa inteira é excluída; as versões publicadas, pausadas ou encerradas e as suas respostas ficam intactas (RN-10).
- **CA-9 (erro)** — Dado um link em título, descrição, campo adaptável ou mensagem final, Quando o pesquisador tenta salvar, Então a ação é recusada (RN-25).
- **CA-10 (erro)** — Dado uma mensagem final com mais de 500 caracteres, Quando o pesquisador tenta salvar, Então a ação é recusada (RN-21).
- **CA-11 (abuso)** — Dado um texto do pesquisador com marcação HTML ou código, Quando o respondente abre a pesquisa, Então o texto aparece como foi escrito e nada é executado (RN-25).

### RF-03 — Publicar e coletar respostas anônimas
O pesquisador publica a pesquisa e compartilha o link, e pode pausar e retomar a coleta; o respondente responde sem se
identificar, no celular ou no computador.

**Critérios de aceite**
- **CA-1 (sucesso)** — Dado uma pesquisa publicada, Quando o respondente envia, Então a resposta é guardada sem dado que o identifique.
- **CA-2 (erro)** — Dado uma pesquisa não publicada, pausada ou encerrada, Quando alguém abre o link, Então não consegue responder.
- **CA-3 (abuso)** — Dado um navegador que já respondeu a pesquisa (em qualquer versão), Quando tenta responder de novo, Então o sistema avisa e não conta nova resposta. A proteção é leve: outro navegador a contorna, e a spec da feature deve dizer isso.
- **CA-4 (sucesso)** — Dado uma nova versão, Quando o pesquisador a publica, Então a versão anterior é encerrada e o mesmo link passa a mostrar a nova (RN-11).
- **CA-5 (sucesso)** — Dado uma versão pausada, Quando alguém abre o link, Então vê o aviso de indisponível e não responde; ao retomar, o mesmo link volta a aceitar respostas (RN-17).
- **CA-6 (erro)** — Dado um item obrigatório em branco, Quando o respondente envia, Então o envio é recusado e a tela indica os itens a corrigir (RN-20).
- **CA-7 (sucesso)** — Dado uma resposta recém-enviada, Quando a plataforma a guarda, Então o respondente vê a mensagem final do pesquisador ou o agradecimento padrão (RN-21).
- **CA-8 (erro)** — Dado uma versão que não está publicada, Quando o pesquisador pede para pausar, ou que não está pausada, Quando pede para retomar, Então o pedido é recusado com aviso e nada muda (RN-17).

### RF-04 — Resultados e encerramento
O pesquisador vê, por versão e por seção, o resultado calculado conforme o método, e encerra a pesquisa.

**Critérios de aceite**
- **CA-1 (sucesso)** — Dado respostas de teste da ficha do método, Quando o pesquisador abre os resultados, Então os valores batem com o teste de referência da ficha.
- **CA-2 (erro)** — Dado uma pesquisa sem respostas, Quando abre os resultados, Então vê o aviso "sem respostas" e nenhum cálculo quebra.
- **CA-3 (sucesso)** — Dado uma pesquisa com duas versões que têm respostas, Quando o pesquisador abre os resultados de uma versão, Então vê só as respostas dela (RN-12).
- **CA-4 (sucesso)** — Dado uma seção idêntica nas duas versões (RN-12), Quando o pesquisador pede a visão combinada, Então o resultado junta as respostas das duas versões; uma seção alterada aparece só por versão (RN-12).
- **CA-5 (sucesso)** — Dado uma versão com a coleta em andamento, Quando o pesquisador abre os resultados, Então vê o resultado parcial de cada seção com "baseado em N respostas" (RN-22, RN-23).
- **CA-6 (sucesso)** — Dado uma versão publicada ou pausada, Quando o pesquisador a encerra, Então ela deixa de aceitar respostas e os resultados e a exportação continuam disponíveis (RN-06, RN-22).
- **CA-7 (erro)** — Dado uma versão em rascunho ou já encerrada, Quando o pesquisador tenta encerrá-la, Então o pedido é recusado com aviso e nada muda.
- **CA-8 (abuso)** — Dado um texto livre do respondente com marcação HTML ou código, Quando o pesquisador abre os resultados, Então o texto aparece como foi escrito e nada é executado (RN-25).

### RF-05 — Várias seções por pesquisa
Uma pesquisa pode combinar métodos diferentes; cada seção calcula pelo seu método, sem misturar escores entre seções.

**Critérios de aceite**
- **CA-1 (sucesso)** — Dado uma pesquisa com seção TFA e seção Likert, Quando há respostas, Então cada seção mostra o seu resultado separado.

### RF-06 — Métodos da etapa 1
O MVP entrega, em ordem, os 7 métodos da etapa 1: TFA; Likert, múltipla escolha e caixas, escala numérica e perguntas
abertas; AIM/IAM/FIM e SUS. Cada um segue a sua ficha em docs/metodos/.

**Critérios de aceite**
- **CA-1 (sucesso)** — Dado cada método, Quando os testes de referência da ficha rodam, Então os resultados batem.
- **CA-2 (aviso)** — Dado uma seção cujos itens são tradução sem validação (o TFA, no MVP), Quando o pesquisador a monta ou o respondente a responde, Então o aviso de tradução não validada aparece aos dois (RN-08).

### RF-07 — Exportar respostas
O pesquisador baixa as respostas de uma versão da pesquisa em CSV.

**Critérios de aceite**
- **CA-1 (sucesso)** — Dado uma pesquisa com respostas, Quando o pesquisador exporta, Então recebe um arquivo com todas elas.
- **CA-2 (abuso)** — Dado a pesquisa de outro pesquisador, Quando alguém tenta exportá-la, Então o acesso é negado.
- **CA-3 (abuso)** — Dado qualquer exportação, Então o arquivo não contém dado que identifique o respondente.
- **CA-4 (erro)** — Dado uma versão sem respostas, Quando o pesquisador exporta, Então vê o aviso "sem respostas" e nenhum arquivo é gerado (RN-24).
- **CA-5 (sucesso)** — Dado uma versão com respostas, Quando o pesquisador exporta, Então o CSV tem uma linha por resposta, os valores brutos de cada item e nenhum escore (RN-24).
- **CA-6 (abuso)** — Dado um valor de texto que começa com `=`, `+`, `-`, `@`, tabulação ou retorno de carro, Quando o pesquisador exporta, Então o CSV o traz com um apóstrofo à frente (RN-24).
- **CA-7 (sucesso)** — Dado uma versão com a coleta em andamento ou já encerrada, Quando o pesquisador exporta, Então recebe as respostas já coletadas (RN-22).

## Regras de negócio
Catálogo único: [regras-de-negocio.md](../requisitos/regras-de-negocio.md). Os critérios de aceite que nascem de
uma regra a citam (RN-xx); a ligação de todos eles com as regras e os casos de uso está na
[matriz de rastreabilidade](../requisitos/rastreabilidade.md). Regras de um método ficam na ficha dele; o TFA, por construto e sem escore único, está na [ficha do TFA](../metodos/tfa.md).

## Requisitos não funcionais
- A página de resposta funciona em celular e computador. O pesquisador usa só computador nesta versão.
- Privacidade: resposta anônima; dados pessoais só do pesquisador (e-mail, senha).
- A plataforma envia e-mail em três casos: confirmação de cadastro, novo link de confirmação e aviso de cadastro com e-mail já existente (RN-09, RN-14). O bloqueio por tentativas (RN-15) não envia e-mail. Como enviar vira ADR quando a stack for decidida.
- Demais metas (desempenho, volume, acessibilidade, retenção): em "Perguntas em aberto".

## Casos de abuso
- Responder várias vezes para distorcer a média (RF-03 CA-3).
- Acessar ou exportar pesquisa de outro pesquisador (RF-01 CA-3, RF-07 CA-2).
- Identificar respondente pela exportação (RF-07 CA-3).

## Dados
- Pesquisador: e-mail e senha (dado pessoal).
- Pesquisa, seções e respostas: sem dado pessoal do respondente.
- Tempo de guarda e pedido de exclusão: em aberto.

## Fora de escopo
Aprovados pelo dono junto com a spec, em 2026-11-24:
- Os 23 métodos das etapas 2 a 5.
- Os modos de modelo travado e editável (só o limitado entra); vira item do roadmap.
- Respostas ligadas à mesma pessoa (pré e pós, Delphi, 360°); depende da decisão de anonimato.
- Vários pesquisadores na mesma pesquisa.
- Outros idiomas além do português.
- Vídeo ou outra mídia para o respondente assistir dentro da pesquisa (decidido em 2026-12-06); candidatas: link de vídeo de sites permitidos ou vídeo enviado à plataforma. Pelo MVP, o Pesquisador compartilha o vídeo por fora, junto com o link da pesquisa. A RN-25 (texto simples, sem links) vale do jeito que está.

## Critério de pronto
O MVP está pronto quando **(a)** os 7 métodos da etapa 1 batem com os testes de referência das fichas e todos os testes
passam, **e (b)** uma pessoa real monta uma pesquisa, publica o link, recebe respostas de pessoas reais e vê o resultado.

## Perguntas em aberto
- [x] Passos 1 e 3 a 7 do fluxo: estão certos? (resolvida pela aprovação da spec, 2026-11-24)
- [ ] Regra de adaptação limitada: o que cada método permite mudar? (o dono decide por método)
- [ ] Modo editável futuro: o resultado deve avisar "instrumento modificado"?
- [x] Versão em português do TFA: decidido em 2026-11-24: itens traduzidos do inglês, como tradução não validada, com aviso (RN-08).
- [ ] Licença de uso dos itens do TFA e do SUS ainda não conferida (fichas). O dono confere a do TFA; bloqueia a tradução e a feature 2.
- [ ] A etapa final de entrega (seção 4.2 do guia) não está no repositório; a ordem usa a sugerida na tabela.
- [ ] Retenção e exclusão de dados (LGPD); a skill `lgpd` ainda não existe.
- [x] Cadastro: confirmar o e-mail: decidido em 2026-11-24 (RN-09).
- [x] Recuperar senha: decidido em 2026-11-24: entra como feature própria do roadmap (1a), logo depois da conta; fora das 7 features do MVP inicial.
- [x] Sair da conta: decidido em 2026-12-06: existe, e a sessão dura 7 dias de inatividade (RN-16).
- [x] Editar ou excluir uma pesquisa: decidido em 2026-12-06: antes de publicar pode; versão publicada fica congelada (RN-10); mudar gera nova versão (RN-11); resultado por versão, com visão combinada de seções iguais (RN-12).
- [x] Formato da exportação: decidido em 2026-12-06: CSV com respostas brutas, por versão, sem escores (RN-24).
- [ ] Metas de desempenho, volume por pesquisa e acessibilidade.
- [ ] Anonimato e ligação de respostas: decidir antes do primeiro método que liga respostas (fora do MVP).
