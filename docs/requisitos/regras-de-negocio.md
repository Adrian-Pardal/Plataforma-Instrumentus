---
titulo: Regras de negócio
proposito: Catalogar cada regra RN-xx do produto uma só vez, com motivo, exemplos, onde é aplicada e que testes a cobrem
status: rascunho
atualizado: 2026-12-06
mantido-por: /regras-negocio
relacionados: [../specs/000-visao-mvp.md, ../produto/glossario.md, README.md]
---

# Regras de negócio

Regras que valem em qualquer tela ou método. Regras de um método só ficam na ficha dele ([docs/metodos](../metodos/README.md)).
Spec, caso de uso e teste citam "RN-xx" em vez de repetir o texto.

### RN-01 — Resposta anônima
- **Enunciado:** a resposta de um respondente não guarda nenhum dado que o identifique, e nenhuma exportação o revela. Dado que identifica é qualquer um que permita descobrir quem respondeu, como nome, e-mail ou endereço de rede (IP).
- **Motivo:** a plataforma promete respostas anônimas (CLAUDE.md §1); sem isso o respondente pode não responder com sinceridade.
- **Valem:** uma resposta guardada só com os valores dos itens e a seção a que pertencem; o marcador do navegador (RN-05) não é guardado junto dela; a resposta guarda só o dia do envio, sem hora nem número sequencial.
- **Não valem:** uma resposta guardada junto com o nome, o e-mail ou o IP do respondente.
- **Exceções:** nenhuma decidida. Métodos que ligam respostas da mesma pessoa (pré e pós, Delphi) estão fora do MVP; a decisão está em [anonimato-e-ligacao-de-respostas.md](anonimato-e-ligacao-de-respostas.md).
- **Origem:** [spec 000](../specs/000-visao-mvp.md), RF-03 CA-1 e RF-07 CA-3; CLAUDE.md §1; resposta do dono em 2026-11-24
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-02 — Acesso só às próprias pesquisas
- **Enunciado:** um pesquisador só vê, altera e exporta as pesquisas que ele criou.
- **Motivo:** cada pesquisador é dono das suas pesquisas e dos dados delas.
- **Valem:** o pesquisador A abre a sua própria lista de pesquisas.
- **Não valem:** o pesquisador A abre, altera ou exporta uma pesquisa do pesquisador B.
- **Exceções:** nenhuma no MVP (várias pessoas na mesma pesquisa está fora de escopo).
- **Origem:** [spec 000](../specs/000-visao-mvp.md), RF-01 CA-3 e RF-07 CA-2; resposta do dono (pergunta 6)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-03 — Seção calcula só pelo seu método
- **Enunciado:** o resultado de uma seção é calculado só com os itens dessa seção e pelo método dela; resultados de seções diferentes não se somam nem se misturam.
- **Motivo:** cada método tem cálculo e validade próprios; misturar escores de métodos diferentes não tem significado.
- **Valem:** uma pesquisa com uma seção TFA e uma seção Likert mostra um resultado para cada.
- **Não valem:** um escore único que soma itens da seção TFA e da seção SUS.
- **Exceções:** nenhuma decidida.
- **Origem:** [spec 000](../specs/000-visao-mvp.md), RF-05 CA-1; resposta do dono (pergunta 2)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-04 — Adaptação limitada do modelo
- **Enunciado:** no modo limitado, o pesquisador só altera os campos que o método do modelo permite; itens, escala e cálculo não mudam.
- **Motivo:** preservar a validade do instrumento e garantir que o cálculo confira com o teste de referência da ficha.
- **Valem:** trocar o nome da intervenção no enunciado de um item do TFA, ou o título da seção.
- **Não valem:** trocar a escala de 1 a 5 do TFA, remover um item ou mudar o cálculo.
- **Exceções:** nenhuma no MVP. Os modos travado e editável estão fora de escopo.
- **Origem:** [spec 000](../specs/000-visao-mvp.md), RF-02 CA-2; resposta do dono (pergunta 4)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-05 — Limite leve de respostas por navegador
- **Enunciado:** um navegador que já enviou resposta a uma pesquisa não gera nova resposta contada nessa pesquisa; o respondente é avisado. O navegador é reconhecido só por um marcador aleatório guardado nele mesmo, sem IP nem dado pessoal (RN-01). A plataforma guarda o marcador numa lista à parte, por pesquisa (vale para qualquer versão dela), só para conferir "já respondeu"; ele não fica ligado ao conteúdo da resposta e nunca é exportado. A lista de marcadores e a de respostas guardam só o dia do envio, sem hora, minuto nem número sequencial, para que não se cruzem (RN-01).
- **Motivo:** reduzir o envio repetido, por erro ou de propósito, sem identificar ninguém.
- **Valem:** o mesmo navegador abre o link de novo e vê o aviso, sem nova resposta contada.
- **Não valem:** o mesmo navegador envia a mesma pesquisa duas vezes e as duas contam; reconhecer o navegador pelo IP.
- **Exceções:** limitação conhecida e aceita: outro navegador ou aba anônima contorna a regra. A proteção não é à prova de fraude.
- **Origem:** [spec 000](../specs/000-visao-mvp.md), RF-03 CA-3; resposta do dono (pergunta 8) e em 2026-11-24
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-06 — Só pesquisa publicada recebe respostas
- **Enunciado:** só uma versão publicada (nem pausada, nem encerrada) aceita respostas.
- **Motivo:** o pesquisador controla quando a coleta começa e termina.
- **Valem:** enviar uma resposta a uma pesquisa publicada.
- **Não valem:** enviar resposta a uma pesquisa ainda não publicada, pausada (RN-17) ou já encerrada; enviar depois de a versão ser pausada ou encerrada, mesmo que a página da pesquisa tenha sido aberta antes.
- **Exceções:** nenhuma decidida.
- **Origem:** [spec 000](../specs/000-visao-mvp.md), RF-03 CA-2
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-07 — Pesquisa sem seção não se publica
- **Enunciado:** uma pesquisa precisa ter pelo menos uma seção para ser publicada.
- **Motivo:** uma pesquisa sem seção não tem nada a responder nem a calcular.
- **Valem:** publicar uma pesquisa com uma ou mais seções.
- **Não valem:** publicar uma pesquisa com zero seções.
- **Exceções:** nenhuma decidida.
- **Origem:** [spec 000](../specs/000-visao-mvp.md), RF-02 CA-3
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-08 — Instrumento traduzido sem validação é sinalizado
- **Enunciado:** quando os itens de uma seção são uma tradução sem validação publicada, a plataforma avisa isso ao pesquisador e ao respondente.
- **Motivo:** quem publica o resultado e quem responde devem saber que o instrumento não é a versão validada; a validade da tradução não está comprovada.
- **Valem:** uma seção TFA com itens traduzidos mostra o aviso "itens traduzidos do inglês; versão em português não validada".
- **Não valem:** a mesma seção sem aviso, ou descrita como "versão validada".
- **Exceções:** o aviso deixa de valer quando a seção usar uma versão validada.
- **Origem:** resposta do dono em 2026-11-24 (versão em português do TFA)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-09 — Só entra na conta quem confirmou o e-mail
- **Enunciado:** um pesquisador só entra na conta depois de confirmar o e-mail do cadastro. O link de confirmação vale 24 horas. Abrir o link só confirma o e-mail; o pesquisador entra depois, pelo UC-02. Um novo link invalida o anterior. O pedido de novo link e o cadastro com uma conta ainda não confirmada reenviam o link, com resposta neutra (RN-14). Os pedidos de novo link e todo cadastro com e-mail já existente (conta confirmada ou não) dividem o mesmo limite: 1 por minuto e 5 por hora por e-mail digitado, tenha conta ou não. Acima do limite a resposta é neutra e nenhum e-mail é enviado.
- **Motivo:** garantir que o e-mail pertence a quem se cadastrou, já que ele identifica o dono das pesquisas (RN-02).
- **Valem:** o pesquisador abre o link em até 24 horas e depois entra com e-mail e senha; pede novo link e recebe outro, e o antigo deixa de valer.
- **Não valem:** entrar com um cadastro cujo e-mail ainda não foi confirmado; entrar direto ao abrir o link de confirmação; usar um link com mais de 24 horas ou já substituído; mais de 5 pedidos de novo link ou cadastros com e-mail existente em uma hora.
- **Exceções:** nenhuma decidida. Limitação conhecida: o limite é por e-mail digitado; quem varre muitos e-mails ou pede novos links para a vítima pode abusar do envio (ver pergunta em aberto).
- **Origem:** resposta do dono em 2026-11-24 (cadastro)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-10 — Versão publicada não se edita nem se exclui
- **Enunciado:** depois de publicada, uma versão da pesquisa não pode ter seções alteradas, adicionadas ou removidas, nem ser excluída.
- **Motivo:** as respostas precisam bater com os itens que foram mostrados; mudar o instrumento no meio da coleta invalida o cálculo por construto (RN-03, RN-04). Para mudar, o Pesquisador cria uma nova versão (RN-11).
- **Valem:** editar ou excluir uma versão ainda não publicada; encerrar uma versão publicada; criar nova versão a partir de uma publicada.
- **Não valem:** editar seção, adicionar seção, remover seção ou excluir uma versão já publicada, pausada ou encerrada.
- **Exceções:** nenhuma decidida. Excluir o rascunho que é a única versão de uma pesquisa nunca publicada exclui a pesquisa inteira (UC-11).
- **Origem:** resposta do dono em 2026-12-06 (editar ou excluir uma pesquisa; novas versões; excluir rascunho)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-11 — Editar uma pesquisa publicada gera nova versão
- **Enunciado:** o Pesquisador que quer mudar uma pesquisa publicada, pausada ou encerrada cria uma nova versão, que começa como cópia da versão mais recente e é editável até ser publicada. As versões são numeradas pela plataforma em sequência (V1, V2...). Só pode existir um rascunho de nova versão por vez. Ao publicar a nova versão, a anterior é encerrada (se ainda estava publicada ou pausada) e o link público continua o mesmo, mostrando a nova versão. Não há limite de versões por pesquisa no MVP.
- **Motivo:** mudar a pesquisa sem perder as respostas já coletadas; só uma versão recebe respostas por vez (RN-06).
- **Valem:** publicar a V2 → a V1 encerra, o link é o mesmo e as novas respostas vão para a V2.
- **Não valem:** duas versões da mesma pesquisa recebendo respostas ao mesmo tempo; dois rascunhos de nova versão ao mesmo tempo; apagar ou alterar as respostas da V1 ao criar ou publicar a V2.
- **Exceções:** nenhuma decidida.
- **Origem:** resposta do dono em 2026-12-06 (novas versões)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-12 — Resultado por versão, com visão combinada só de seções iguais
- **Enunciado:** o resultado é calculado separadamente por versão. A visão combinada junta respostas de versões diferentes só para uma seção que ficou idêntica entre elas. Uma seção é idêntica quando tem o mesmo método, a mesma versão do instrumento, os mesmos itens, escala e cálculo e os mesmos valores nos campos adaptáveis; qualquer diferença a torna alterada.
- **Motivo:** aproveitar os dados antigos sem misturar itens diferentes e invalidar o cálculo do método (RN-03).
- **Valem:** a média da seção "Carga" juntando a V1 e a V2, se a seção não mudou.
- **Não valem:** uma média única misturando uma seção alterada com a sua versão anterior; juntar uma seção cujo campo adaptável mudou.
- **Exceções:** nenhuma decidida.
- **Origem:** resposta do dono em 2026-12-06 (métricas entre versões)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-13 — Senha de no mínimo 10 caracteres
- **Enunciado:** a senha do cadastro tem no mínimo 10 caracteres, sem exigir símbolo ou letra maiúscula; senhas muito comuns são recusadas.
- **Motivo:** o tamanho protege mais do que regras de composição e é fácil de explicar.
- **Valem:** uma senha de 10 ou mais caracteres que não esteja na lista de senhas comuns.
- **Não valem:** senha com 9 caracteres ou menos; senha da lista de comuns, como "1234567890".
- **Exceções:** nenhuma decidida.
- **Origem:** resposta do dono em 2026-12-06 (regras de senha)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-14 — A plataforma não revela quem tem conta
- **Enunciado:** nenhuma tela revela se um e-mail tem conta: o login errado, o login de conta não confirmada, o cadastro com e-mail já existente, o pedido de novo link de confirmação, o limite de reenvio (RN-09) e o bloqueio por tentativas (RN-15) recebem resposta neutra. O aviso real do cadastro com e-mail já existente vai por e-mail; o bloqueio por tentativas não envia e-mail.
- **Motivo:** impedir que alguém descubra quem tem conta (RF-01 CA-2).
- **Valem:** "se o e-mail for válido, enviamos instruções" no cadastro com e-mail existente; a mesma mensagem de login errado para e-mail sem conta, senha errada e conta não confirmada.
- **Não valem:** "e-mail já cadastrado" ou "confirme o seu e-mail" na tela; uma mensagem de bloqueio que só aparece para e-mails com conta.
- **Exceções:** nenhuma decidida.
- **Origem:** resposta do dono em 2026-12-06 (e-mail já cadastrado; conta não confirmada)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-15 — Bloqueio temporário após tentativas erradas
- **Enunciado:** após 5 tentativas de entrar erradas seguidas com o mesmo e-mail, a entrada com esse e-mail espera 15 minutos. A contagem vale para qualquer e-mail digitado, tenha conta ou não, e a mensagem de bloqueio é a mesma nos dois casos (RN-14).
- **Motivo:** barrar a adivinhação de senha sem revelar quem tem conta.
- **Valem:** a 6ª tentativa dentro dos 15 minutos é recusada, mesmo com a senha certa; o mesmo bloqueio para um e-mail sem conta.
- **Não valem:** bloquear sem aviso por tempo indeterminado; bloquear só e-mails que têm conta.
- **Exceções:** nenhuma decidida. Limitação conhecida: alguém pode bloquear de propósito, por 15 minutos, a entrada de um e-mail que não é o dele (ver pergunta em aberto).
- **Origem:** resposta do dono em 2026-12-06 (limite de tentativas; bloqueio neutro)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-16 — Sessão de 7 dias e saída da conta
- **Enunciado:** o pesquisador continua dentro por até 7 dias de inatividade e pode sair da conta quando quiser.
- **Motivo:** conforto de uso sem deixar a conta aberta em computador compartilhado.
- **Valem:** voltar em até 7 dias sem entrar de novo; usar "Sair" e precisar entrar de novo.
- **Não valem:** continuar dentro depois de 7 dias de inatividade ou depois de sair.
- **Exceções:** nenhuma decidida.
- **Origem:** resposta do dono em 2026-12-06 (sair da conta e duração da sessão)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-17 — Pausar e retomar uma versão publicada
- **Enunciado:** o Pesquisador pode pausar uma versão publicada e retomá-la depois. Pausada, a versão não aceita respostas, o link mostra "esta pesquisa está temporariamente indisponível" e a versão continua congelada (RN-10). Retomar devolve a versão a publicada, com o mesmo link e as respostas já coletadas intactas. Uma versão pausada pode ser encerrada, e publicar uma nova versão encerra a pausada (RN-11).
- **Motivo:** controlar a coleta sem encerrá-la de vez.
- **Valem:** pausar uma versão publicada; retomar uma pausada; encerrar uma pausada.
- **Não valem:** pausar um rascunho ou uma versão encerrada; retomar uma versão encerrada; editar uma versão pausada.
- **Exceções:** nenhuma decidida.
- **Origem:** resposta do dono em 2026-12-06 (despublicar sem encerrar)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-18 — Pesquisa tem título e descrição
- **Enunciado:** toda versão tem título obrigatório (até 120 caracteres) e descrição opcional (até 1.000 caracteres), mostrados ao Respondente como texto simples (RN-25).
- **Motivo:** o Pesquisador identifica a pesquisa na lista e o Respondente sabe do que se trata.
- **Valem:** título de 1 a 120 caracteres; descrição vazia ou de até 1.000 caracteres.
- **Não valem:** título vazio ou com mais de 120 caracteres; descrição com mais de 1.000.
- **Exceções:** nenhuma decidida.
- **Origem:** resposta do dono em 2026-12-06 (dados próprios da pesquisa)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-19 — Até 10 seções por versão
- **Enunciado:** uma versão tem de 1 a 10 seções (o mínimo de 1 vem da RN-07). Antes de publicar, o Pesquisador pode reordenar as seções.
- **Motivo:** questionários enormes cansam o Respondente e prejudicam a taxa de resposta.
- **Valem:** versão com 10 seções; reordenar um rascunho.
- **Não valem:** adicionar a 11ª seção; reordenar uma versão já publicada (RN-10).
- **Exceções:** nenhuma decidida.
- **Origem:** resposta do dono em 2026-12-06 (reordenar e limite de seções)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-20 — Itens obrigatórios, exceto onde o método permitir
- **Enunciado:** todo item é obrigatório por padrão: o envio só é aceito com todos os itens respondidos e dentro da escala. O Pesquisador só pode marcar um item como opcional em métodos cuja ficha permita (por exemplo, Perguntas abertas, para sugestões em texto). Itens de instrumentos validados, como TFA e SUS, são sempre obrigatórios.
- **Motivo:** o resultado não tem lacunas e o cálculo dos instrumentos validados não muda (RN-03, RN-04).
- **Valem:** item de Perguntas abertas marcado como opcional e deixado em branco.
- **Não valem:** enviar com um item obrigatório em branco; marcar como opcional um item do TFA.
- **Exceções:** nenhuma decidida. Enquanto nenhuma ficha permitir, todo item é obrigatório.
- **Origem:** resposta do dono em 2026-12-06 (itens obrigatórios)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-21 — Mensagem final da pesquisa
- **Enunciado:** a pesquisa tem uma mensagem final opcional (texto simples, até 500 caracteres, sem links, RN-25), mostrada ao Respondente depois do envio. Se estiver vazia, a plataforma mostra "Obrigado, sua resposta foi enviada".
- **Motivo:** o Pesquisador fala com o Respondente sem abrir caminho para links maliciosos numa tela de confiança.
- **Valem:** texto de até 500 caracteres; mensagem vazia (usa o agradecimento padrão).
- **Não valem:** mais de 500 caracteres; link na mensagem.
- **Exceções:** nenhuma decidida.
- **Origem:** resposta do dono em 2026-12-06 (o que o Respondente vê depois de enviar)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-22 — Resultados e exportação a qualquer momento
- **Enunciado:** o Pesquisador vê resultados e exporta as respostas de uma versão sua publicada, pausada ou encerrada, inclusive com a coleta em andamento.
- **Motivo:** acompanhar a coleta; depois de encerrar, os dados continuam acessíveis.
- **Valem:** ver resultados parciais; exportar uma versão encerrada.
- **Não valem:** exigir encerrar para ver resultados; ver ou exportar versão de outro Pesquisador (RN-02).
- **Exceções:** nenhuma decidida.
- **Origem:** resposta do dono em 2026-12-06 (quando ver resultados e exportar)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-23 — O resultado mostra quantas respostas o calculam
- **Enunciado:** a seção com ao menos 1 resposta é calculada e mostra "baseado em N respostas". Sem nenhuma resposta, mostra "sem respostas" e não calcula.
- **Motivo:** o Pesquisador julga o peso do número; resultado parcial não pode parecer definitivo.
- **Valem:** "baseado em 2 respostas" com o escore calculado; "sem respostas" quando não há nenhuma.
- **Não valem:** esconder o N; calcular uma seção sem respostas.
- **Exceções:** nenhuma decidida.
- **Origem:** resposta do dono em 2026-12-06 (poucas respostas)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-24 — Exportação em CSV com respostas brutas, por versão
- **Enunciado:** a exportação gera um arquivo CSV (UTF-8) da versão escolhida: uma linha por resposta, uma coluna por item, valores brutos (itens invertidos não são invertidos) e a versão (coluna "versão", com o número da versão da pesquisa: V1, V2…). Não inclui escores nem dado que identifique o respondente (RN-01). Valores de texto que começam com `=`, `+`, `-`, `@`, tabulação ou retorno de carro saem com um apóstrofo à frente, para não serem executados como fórmula na planilha; a documentação da exportação avisa que o texto muda em um caractere. Versão sem respostas: a plataforma avisa "sem respostas" e não gera arquivo.
- **Motivo:** abre em qualquer planilha, serve para análise externa e para conferir os cálculos.
- **Valem:** CSV com os valores que o respondente marcou, uma linha por resposta.
- **Não valem:** arquivo com escores calculados; arquivo vazio de uma versão sem respostas; qualquer coluna que identifique o respondente; texto exportado que começa com `=`, `+`, `-`, `@`, tabulação ou retorno de carro sem neutralização.
- **Exceções:** nenhuma decidida.
- **Origem:** resposta do dono em 2026-12-06 (formato e conteúdo da exportação; exportar versão sem respostas)
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

### RN-25 — Texto digitado é texto simples
- **Enunciado:** todo texto que o Pesquisador escreve e que o Respondente vê (título, descrição, campos adaptáveis e mensagem final) é texto simples, sem links, e é mostrado sempre como texto, nunca como HTML ou código. O texto livre que o Respondente digita (RN-20) também é mostrado ao Pesquisador sempre como texto, nunca como HTML ou código; esse texto não é filtrado por links. Link é qualquer texto com `://`, que comece com `www.` ou com `javascript:`, `data:` ou `mailto:`; domínio solto (como "exemplo.com") não é tratado como link nesta versão.
- **Motivo:** impedir link malicioso e código que rode no navegador de quem responde, numa tela de confiança, e no do Pesquisador, que está dentro da conta.
- **Valem:** um título com `<b>` que aparece literalmente na tela; texto sem links; um texto livre do Respondente com `<script>` que aparece como está escrito nos resultados.
- **Não valem:** link em qualquer campo do Pesquisador; marcação do Pesquisador ou do Respondente interpretada pelo navegador.
- **Exceções:** nenhuma decidida.
- **Origem:** revisão de 2026-12-06 e resposta do dono na mesma data
- **Aplicada em:** a preencher na implementação
- **Testes:** a preencher
- **Status:** Vigente

## Perguntas em aberto
- [x] **RN-01:** decidido em 2026-11-24: o IP também é dado que identifica (ver RN-01).
- [x] **RN-05:** decidido em 2026-11-24: só um marcador no próprio navegador, sem IP (ver RN-05).
- [ ] **RN-04:** para cada método, quais campos são adaptáveis, e quais itens podem ser opcionais (RN-20)? (já está nas perguntas em aberto da spec 000; decidir por método)
- [ ] **RN-08:** qual é o texto exato do aviso?
- [ ] **RN-08:** a regra vale para qualquer método traduzido no futuro, ou só para o TFA?
- [x] **RN-09:** decidido em 2026-12-06: o link vale 24 horas (ver RN-09).
- [x] **RN-09:** decidido em 2026-12-06: pede-se novo link pelo e-mail, com resposta neutra (ver RN-09, RN-14).
- [x] **RN-09:** decidido em 2026-12-06: e-mail já cadastrado recebe resposta neutra; conta não confirmada recebe novo link (ver RN-09, RN-14).
- [x] **RN-09:** decidido em 2026-12-06: 1 pedido por minuto e 5 por hora por e-mail digitado (ver RN-09).
- [x] **RN-10:** decidido em 2026-12-06: rascunho se exclui com confirmação; o da V1 de uma pesquisa nunca publicada exclui a pesquisa inteira (ver UC-11).
- [ ] **RN-10:** um pedido de exclusão de dados de um respondente (LGPD) conflita com o congelamento da versão publicada?
- [x] **RN-11:** decidido em 2026-12-06: vale criar nova versão a partir de uma versão encerrada (ver RN-11).
- [x] **RN-11:** decidido em 2026-12-06: um rascunho de nova versão por vez, mesmo enquanto a atual coleta; versões numeradas V1, V2... (ver RN-11).
- [x] **RN-11:** decidido em 2026-12-06: sem limite de versões no MVP (ver RN-11).
- [x] **RN-12:** decidido em 2026-12-06: a visão combinada entra no MVP.
- [x] **RN-12:** decidido em 2026-12-06: seção idêntica exige também os mesmos valores nos campos adaptáveis (ver RN-12).
- [x] **RN-24:** decidido em 2026-12-06: textos que começam com `=`, `+`, `-` ou `@` são neutralizados com um apóstrofo no CSV (ver RN-24).
- [x] **RN-24:** decidido em 2026-12-06: tabulação e retorno de carro entram na lista de neutralização; conferir a lista na OWASP ao implementar (ver RN-24).
- [x] **RN-09:** decidido em 2026-12-06: o cadastro repetido divide o limite do pedido de novo link (ver RN-09).
- [x] **RN-05:** decidido em 2026-12-06: o marcador fica numa lista à parte, nunca ligado à resposta nem exportado (ver RN-05).
- [x] **RN-05:** decidido em 2026-12-06: o limite vale por pesquisa, em qualquer versão; as listas guardam só o dia (ver RN-05).
- [x] **RN-25:** decidido em 2026-12-06: todo texto do Pesquisador é simples, sem links e mostrado escapado; o texto livre do Respondente também é mostrado só como texto; link é `://`, `www.`, `javascript:`, `data:` ou `mailto:` (ver RN-25).
- [ ] **RN-15:** vale limitar também por origem da tentativa e do envio de e-mail (RN-09, RN-15), para impedir abuso e o bloqueio da conta de outra pessoa, sem guardar IP (RN-05)? Decidir com a stack, em ADR.
- [x] **Termos:** decidido em 2026-12-06: "resposta" é o conjunto enviado e "valor" é o que se marca num item (ver [glossário](../produto/glossario.md)).
