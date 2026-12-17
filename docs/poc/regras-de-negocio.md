# Regras de negócio da primeira PoC

**Status:** especificação em consolidação. As decisões identificadas como
pendentes permanecem em aberto e precisam ser aprovadas antes da implementação
das funcionalidades que delas dependem.

## 1. Objetivo da PoC

Validar, com um grupo pequeno de aproximadamente 6 a 10 amigos, clubes de
escuta organizados em rodadas temáticas. Cada rodada reúne participantes,
indicações de álbuns, avaliações e um prazo. A experiência deve permitir que
as pessoas descubram e avaliem álbuns sem revelar antecipadamente quem os
indicou nem as avaliações dos demais.

## 2. Estado atual do repositório

Antes da elaboração desta especificação, o único arquivo rastreado era o
`README.md`, com o título “FavTracks” e a
descrição “Um Sistema para compartilhar e dar notas ao seus albuns Favoritos”.
Não foram encontrados projetos, arquivos de solução, código-fonte, testes,
configurações de dependências ou documentação técnica. Portanto, não é possível
identificar tecnologias ou versões, nem confirmar funcionalidades já
implementadas. A existência do diretório `.vs/` não rastreado não comprova a
existência de um projeto; seu conteúdo não foi alterado.

Não há `AGENTS.md` aplicável nem convenção de documentação identificável no
repositório. Este arquivo estabelece a documentação inicial da PoC.

## 3. Conceitos básicos

- **Grupo:** espaço permanente que reúne membros.
- **Rodada:** atividade de um grupo, com tema, participantes, indicações,
  avaliações e prazo.
- **Participante previsto:** pessoa incluída na rodada antes de suas
  indicações serem consideradas completas. Como a lista é fechada ou pode
  mudar durante a rodada ainda não foi decidido (ver DP-007 e DP-008).
- **Indicação:** álbum associado a uma rodada por um participante.
- **Avaliação:** nota atribuída a um álbum indicado por um participante.
- **Encerramento:** transição da rodada para o estado em que autores,
  avaliações dos demais e ranking podem ser revelados conforme as regras.

### Papéis e relações

Os termos abaixo identificam relações distintas. A especificação não presume
que tenham permissões administrativas já definidas:

- **Membro do grupo:** pessoa que pertence ao espaço permanente do grupo.
  Ser membro, por si só, não significa participar de todas as rodadas.
- **Participante de uma rodada:** membro (ou pessoa admitida segundo uma
  política ainda a definir) incluído na lista daquela rodada. A lista e as
  alterações durante a rodada dependem de DP-007 e DP-008.
- **Autor de uma indicação:** participante que registrou uma indicação
  específica. Essa identidade é informação protegida até o encerramento
  (RN-003 e RN-004).
- **Autor de uma avaliação:** participante que registrou uma avaliação
  específica. Sua própria avaliação pode ser consultada por ele; as avaliações
  dos demais permanecem ocultas até o encerramento (RN-005). A identidade do
  autor de cada avaliação não tem uma regra de revelação independente
  confirmada. Revelar a nota não define, por si só, se ela será assinada.
- **Organizador:** pessoa que prepara ou coordena uma rodada. O conceito é
  usado para discutir operações administrativas nas pendências, mas suas
  permissões (por exemplo, remover participantes ou encerrar manualmente)
  ainda não foram aprovadas.

## 4. Escopo

### Dentro do escopo

- Grupos com membros e rodadas temáticas.
- Uma indicação por participante em cada rodada (RN-001).
- Revelação coordenada de álbuns e anonimato de seus autores até o
  encerramento (RN-002 a RN-004).
- Avaliações em escala de 0 a 5 estrelas e consulta individual à própria
  avaliação antes do encerramento (RN-005 e RN-006).
- Ranking automático após encerramento, sujeito à definição da fórmula e
  elegibilidade (RN-007).
- Busca de álbuns por API para apoiar indicações, sem exigir conta em serviço
  de streaming (RN-008).

### Fora do escopo desta PoC

- Feed social.
- Comunidades e fóruns dentro da aplicação.
- Perfis públicos completos de críticas.
- Avaliação individual de músicas.
- Editor de listas e tierlists.
- Reprodução de áudio.
- Monitoramento automático de escuta, inclusive pelo Spotify (RN-009).

## 5. Regras confirmadas

- **RN-001 — Uma indicação por participante:** cada participante indica um
  álbum por rodada.
  - **Aceite:** Dado que uma pessoa está incluída como participante de uma
    rodada, quando registra uma indicação para essa rodada, então essa
    indicação conta como a única indicação dessa pessoa na rodada.
- **RN-002 — Revelação após indicações:** os álbuns indicados só são
  revelados ao grupo depois que todos os participantes previstos concluírem
  suas indicações.
  - **Aceite:** Dado que há ao menos um participante previsto que ainda não
    concluiu sua indicação, quando outro participante consulta os álbuns da
    rodada, então a lista de álbuns indicados ainda não é revelada ao grupo.
  - **Aceite:** Dado que todos os participantes previstos concluíram suas
    indicações, quando o grupo consulta a rodada, então vê os álbuns
    indicados, sem a identidade de quem os indicou.
- **RN-003 — Autoria anônima durante a rodada:** após a revelação dos álbuns,
  a identidade de quem indicou cada um continua oculta aos demais
  participantes.
  - **Aceite:** Dado que os álbuns foram revelados e a rodada ainda não foi
    encerrada, quando um participante consulta uma indicação que não é sua,
    então não recebe a identidade de seu autor.
- **RN-004 — Revelação de autoria no encerramento:** os autores das
  indicações são revelados apenas no encerramento da rodada.
  - **Aceite:** Dado que a rodada ainda não foi encerrada, quando um
    participante consulta as indicações de outras pessoas, então não recebe a
    identidade de quem indicou cada álbum.
  - **Aceite:** Dado que a rodada foi encerrada, quando um participante
    consulta os resultados, então pode ver os autores das indicações.
- **RN-005 — Notas e ranking ocultos:** as notas dos demais participantes e
  o ranking permanecem ocultos até o encerramento. Cada pessoa pode consultar
  sua própria avaliação.
  - **Aceite:** Dado que um participante registrou uma avaliação e a rodada
    ainda não foi encerrada, quando consulta suas avaliações, então pode
    consultar a própria nota e não recebe notas de outros participantes nem
    ranking.
  - **Aceite:** Dado que a rodada ainda não foi encerrada, quando qualquer
    participante consulta os resultados, então as notas dos demais e o ranking
    não são expostos.
  - **Aceite:** Dado que a rodada foi encerrada, quando um participante
    consulta os resultados, então as notas dos demais podem ser reveladas.
- **RN-006 — Escala de notas:** a avaliação utiliza uma escala de 0 a 5
  estrelas. O intervalo entre notas ainda precisa ser definido (DP-003).
  - **Aceite:** Dado que um participante está registrando uma avaliação,
    quando escolhe uma nota, então o valor deve estar entre 0 e 5 estrelas,
    inclusive, usando apenas intervalos que venham a ser aprovados em DP-003.
- **RN-007 — Ranking após encerramento:** após o encerramento, haverá um
  ranking automático baseado nas notas. A fórmula e os critérios de
  elegibilidade ainda precisam ser detalhados (DP-001, DP-011 e DP-012).
  - **Aceite:** Dado que a rodada foi encerrada e existem avaliações
    elegíveis conforme regras a aprovar, quando os resultados são consultados,
    então o sistema apresenta um ranking automático baseado nessas avaliações.
    Este critério não fixa fórmula, elegibilidade, arredondamento ou desempate.
- **RN-008 — Busca de álbuns:** a PoC deve oferecer busca de álbuns por API
  para facilitar as indicações. Não é obrigatório possuir conta em streaming.
  - **Aceite:** Dado que um participante prepara uma indicação, quando
    pesquisa um álbum, então a PoC oferece busca de álbuns por API sem exigir
    conta em serviço de streaming. Este critério não afirma que a integração
    exista hoje nem escolhe um provedor.
- **RN-009 — Sem monitoramento automático:** o monitoramento automático de
  escuta pelo Spotify está fora da primeira PoC.
  - **Aceite:** Dado que uma rodada está em andamento, quando um participante
    ouve um álbum no Spotify, então a PoC não monitora essa escuta
    automaticamente. Isso não pressupõe um registro manual de escuta.

## 6. Propostas ainda não aprovadas

As propostas abaixo não são regras confirmadas e não devem ser tratadas como
requisitos aprovados:

- Confirmação manual de escuta por botão “Ouvi” (DP-004).
- Comentário opcional junto à nota, oculto até o encerramento (DP-005).
- Intervalos de meia estrela (DP-003).
- Inclusão da nota de quem indicou na média (DP-001).
- Junção de indicações repetidas em uma entrada (DP-002).
- Prazos separados para indicação e avaliação (DP-006).
- Encerramento antecipado quando todos finalizarem (DP-010).
- Cadastro manual de álbum quando a busca externa não atender (decisão
  adicional DP-013).
- **Proposta técnica:** avaliar MusicBrainz como fonte de catálogo e Cover
  Art Archive como fonte de capas. A integração não está confirmada,
  implementada ou validada; a seleção de provedores e seu comportamento
  dependem de decisão técnica posterior (DP-013).

## 7. Decisões pendentes

As recomendações são sugestões para discussão, não decisões tomadas. As
consequências descrevem alternativas de produto; as funcionalidades listadas
dependem da resposta indicada.

### Registro das respostas recebidas nesta revisão

- **DP-001:** recebido literalmente como `[decisão tomada pelo grupo]`. O
  texto não indica se a nota do próprio indicado entra no resultado; nenhuma
  opção foi incorporada.
- **DP-002:** recebido literalmente como `[decisão tomada pelo grupo]`. O
  texto não indica como tratar álbuns repetidos; nenhuma opção foi incorporada.
- **DP-003:** informado como “ainda pendente”; permanece pendente.
- **DP-004 a DP-013:** nenhuma resposta foi fornecida nesta revisão;
  permanecem pendentes.
- **Contradições com RN confirmadas:** nenhuma resposta acionável foi recebida,
  portanto nenhuma contradição foi identificada e nenhuma regra confirmada
  foi substituída.

### DP-001 — A nota do próprio indicado entra no resultado?

- **Pergunta:** a nota atribuída pelo autor da indicação ao próprio álbum
  participa da média/ranking?
- **Opções:** incluir; excluir; permitir autoavaliação, mas exibi-la
  separadamente sem peso no ranking.
- **Recomendação:** excluir do ranking ou apresentar separadamente, para que
  a avaliação do álbum reflita as opiniões dos outros participantes sem
  impedir o autor de registrar sua opinião.
- **Consequências:** incluir aumenta o peso de quem escolheu o álbum; excluir
  requer identificar o autor na apuração; separar exige distinguir nota
  pessoal de nota agregada.
- **Dependem da resposta:** regra de elegibilidade, cálculo da média,
  agregação e apresentação do ranking.

### DP-002 — Como tratar álbuns repetidos?

- **Pergunta:** duas indicações do mesmo álbum na rodada devem virar uma
  entrada única ou permanecer como indicações separadas?
- **Opções:** consolidar em uma entrada; manter entradas separadas; bloquear
  duplicatas no momento da indicação.
- **Recomendação:** consolidar por identidade de catálogo e preservar a
  relação com cada autor, sujeita à RN-004.
- **Consequências:** consolidação evita avaliações duplicadas, mas requer
  definir como representar múltiplos autores; entradas separadas mantêm cada
  indicação independente e podem duplicar avaliações; rejeitar um álbum como
  “já indicado” denunciaria uma indicação alheia antes da revelação (RN-002).
- **Dependem da resposta:** modelo de indicação/álbum, validação, revelação,
  formulário de avaliação e cálculo do ranking.

### DP-003 — Quais intervalos usar na escala de 0 a 5?

- **Pergunta:** quais valores discretos são aceitos entre 0 e 5 estrelas?
- **Opções:** estrelas inteiras; incrementos de meia estrela; outro
  incremento explicitamente definido.
- **Recomendação:** incrementos de meia estrela para permitir nuance sem
  complexidade excessiva na PoC.
- **Consequências:** inteiros simplificam entrada e agregação, mas reduzem
  nuance; meios pontos aumentam a expressão e exigem validação/formatação
  consistentes; incrementos menores aumentam precisão aparente e complexidade.
- **Dependem da resposta:** controles de entrada, validação, persistência,
  exibição e cálculo de médias.

### DP-004 — É necessária confirmação manual de escuta?

- **Pergunta:** uma pessoa precisa marcar “Ouvi” antes de poder avaliar?
- **Opções:** exigir confirmação; oferecer confirmação opcional; não incluir
  confirmação.
- **Recomendação:** não exigir um fluxo adicional na primeira PoC; se houver
  interesse de pesquisa, manter a confirmação opcional e informativa.
- **Consequências:** exigir reduz avaliações sem escuta declarada, mas
  depende de uma declaração manual e bloqueia a avaliação até sua conclusão;
  opcional coleta um sinal sem bloquear; omitir simplifica o fluxo, sem
  registrar essa informação.
- **Dependem da resposta:** estado de escuta, interface, validação e eventuais
  pré-condições de avaliação. Nenhuma opção implica monitoramento automático
  de reprodução.

### DP-005 — Haverá comentários? Quando serão visíveis?

- **Pergunta:** participantes podem adicionar comentário à avaliação e, se
  sim, quem pode vê-lo e quando?
- **Opções:** sem comentários; comentário opcional privado ao autor; comentário
  opcional revelado no encerramento; comentário visível antes do encerramento.
- **Recomendação:** se comentários forem aprovados, torná-los opcionais e
  revelá-los somente no encerramento, alinhando-os ao sigilo das avaliações.
- **Consequências:** omitir comentários simplifica a PoC; mantê-los privados
  exige escopo de acesso individual; revelá-los no encerramento exige
  sincronizar sua visibilidade com a nota; revelá-los antes pode influenciar
  avaliações e conflitar com o sigilo pretendido.
- **Dependem da resposta:** modelo de avaliação, interface, armazenamento,
  autorização e payloads de leitura antes/depois do encerramento.

### DP-006 — Quais prazos e fuso horário se aplicam?

- **Pergunta:** haverá um prazo único ou prazos distintos para indicação e
  avaliação, e em qual fuso serão definidos e apresentados?
- **Opções:** um prazo para a rodada; prazos separados; prazo definido como
  data/hora local do grupo; prazo armazenado e comunicado em UTC com
  apresentação no fuso escolhido.
- **Recomendação:** decidir prazos de indicação e avaliação separadamente;
  armazenar instantes de prazo de forma inequívoca e exibi-los no fuso
  explicitamente selecionado para o grupo.
- **Consequências:** um prazo único simplifica a configuração, mas pode
  encurtar uma das etapas; dois prazos permitem mais controle e estados
  adicionais; fuso explícito reduz ambiguidades em mudanças de horário e
  participantes em zonas diferentes.
- **Dependem da resposta:** configuração da rodada, validação temporal,
  notificações/lembretes (se incluídos), transições de estado e testes de
  datas.
- **Lacuna de recuperação:** se uma alteração de prazo coincidir com uma
  indisponibilidade, falta definir qual instante vale e como tratar ações
  afetadas. A recomendação sobre fuso não responde a essa questão.

### DP-007 — O que acontece se participantes atrasarem?

- **Pergunta:** se alguém não indicar ou não avaliar até o prazo, a rodada
  deve esperar, permitir remoção/exclusão dessa pessoa ou avançar sem ela?
- **Opções:** aguardar sem encerramento; encerrar a etapa e excluir a pessoa
  da rodada; permitir que o organizador a remova; usar uma política definida
  previamente para a rodada.
- **Recomendação:** definir uma política explícita antes da rodada, com
  transição por prazo e possibilidade controlada de remoção pelo organizador,
  sem inventar indicações ou notas.
- **Consequências:** aguardar pode bloquear a rodada indefinidamente; excluir
  automaticamente muda a lista da rodada, não a composição do grupo; remoção manual
  exige permissões e auditoria; política prévia torna o comportamento
  previsível, mas requer comunicar a regra aos participantes.
- **Dependem da resposta:** estados de participante, lembretes, permissões do
  organizador, cálculo de conclusão e condições de encerramento.

### DP-008 — Participantes podem entrar ou sair durante uma rodada?

- **Pergunta:** a lista de participantes fica fixa após o início da rodada?
- **Opções:** bloquear alterações; permitir entrada apenas antes da
  revelação; permitir entrada/saída em qualquer etapa com regras de
  elegibilidade.
- **Recomendação:** congelar a lista ao iniciar indicações; alterações
  posteriores devem exigir cancelamento/reinício ou regra explícita aprovada.
- **Consequências:** lista fixa mantém estável o denominador de conclusão
  previsto na RN-002; entrada posterior pode exigir indicação retroativa e
  expor álbuns; saída posterior muda denominadores e elegibilidade; alterações
  flexíveis precisam registrar o instante e o efeito de cada mudança.
- **Dependem da resposta:** gestão de membros da rodada, contagem de
  indicações, acesso aos álbuns, elegibilidade de avaliação e ranking.

### DP-009 — Indicações e avaliações podem ser editadas?

- **Pergunta:** até que momento o participante pode alterar uma indicação ou
  uma avaliação?
- **Opções:** editar até os respectivos prazos; editar indicação apenas
  antes da revelação e avaliação até o encerramento; não permitir edição após
  envio.
- **Recomendação:** permitir edição até o prazo da etapa, com indicação
  imutável após revelação e avaliação imutável após encerramento.
- **Consequências:** edição até o prazo permite corrigir erros, mas exige
  atualizar estados; imutabilidade simplifica histórico e reduz mudanças
  tardias, mas dificulta correções; edição após revelação pode comprometer a
  previsibilidade e exigir novas regras.
- **Dependem da resposta:** comandos de edição, validação por estado, registro
  de alterações e auditoria.

### DP-010 — Quando a rodada é encerrada?

- **Pergunta:** a rodada encerra apenas no prazo, quando todos concluem, por
  ação do organizador, ou por combinação dessas condições?
- **Opções:** apenas no prazo; antecipadamente quando todos concluem; por
  ação do organizador; combinação de conclusão unânime e limite máximo.
- **Recomendação:** encerrar antecipadamente quando todos os participantes
  elegíveis concluírem, com limite máximo e tratamento de atrasos definidos
  em DP-006/007.
- **Consequências:** prazo fixo é previsível, mas mantém a rodada aberta sem
  necessidade; conclusão unânime acelera a revelação, mas pode ficar bloqueada
  por um participante; ação manual exige permissões e intervenção; combinação
  exige definir precedência e estado de exceção.
- **Dependem da resposta:** máquina de estados, revelação de autores e notas,
  cálculo do ranking e operações do organizador.

### DP-011 — Como tratar avaliações ausentes?

- **Pergunta:** uma avaliação não enviada até o prazo exclui o participante
  daquela avaliação, bloqueia o encerramento ou recebe algum valor?
- **Opções:** excluir a avaliação ausente do cálculo; bloquear até resolução;
  aplicar valor padrão.
- **Recomendação:** nunca criar nota por padrão; excluir ausências do cálculo
  e revelar a quantidade de avaliações válidas, sujeito à política de atraso
  da DP-007.
- **Consequências:** exclusão mantém notas efetivamente dadas, mas altera o
  número de avaliações por álbum; bloqueio pode impedir encerramento; valor
  padrão introduz uma avaliação que a pessoa não atribuiu e distorce o
  ranking.
- **Dependem da resposta:** validação de conclusão, denominador da média,
  elegibilidade, apresentação de resultados e encerramento.

### DP-012 — Como calcular o ranking e resolver empates?

- **Pergunta:** qual estatística ordena os álbuns e como serão exibidos
  resultados com a mesma pontuação?
- **Opções:** média aritmética; outra fórmula definida; empates compartilhados;
  desempate secundário; ordem estável sem declarar vencedor único.
- **Recomendação:** começar com média aritmética das avaliações elegíveis,
  exibir empates como empates e definir mínimo de avaliações antes de
  apresentar ranking definitivo.
- **Consequências:** média é simples e compreensível, mas sensível a pequenas
  amostras; mediana ou outra fórmula reduz certos efeitos, mas exige
  explicação; empate compartilhado é transparente; desempate secundário
  impõe uma nova regra; ordem estável facilita apresentação sem significar
  superioridade.
- **Dependem da resposta:** agregação, ordenação, precisão/arredondamento,
  apresentação e testes do ranking. A fórmula também depende de DP-001,
  DP-002 e DP-011.

### DP-013 — Quais fontes e alternativas de catálogo serão usadas?

- **Pergunta:** quais fontes de busca/capa serão integradas e será permitido
  cadastrar um álbum manualmente quando a busca não retornar resultado?
- **Opções:** escolher provedor(es) após validação técnica; aceitar múltiplas
  fontes; permitir ou não cadastro manual como alternativa.
- **Recomendação:** avaliar MusicBrainz e Cover Art Archive como candidatos,
  validar disponibilidade, termos, limites e cobertura antes de confirmar;
  considerar cadastro manual de contingência se a busca não cobrir os álbuns
  esperados pelo grupo.
- **Consequências:** provedor único simplifica integração, mas pode ter
  lacunas; múltiplas fontes aumentam cobertura e complexidade; cadastro manual
  melhora completude, mas pode criar duplicatas e exige campos mínimos e
  validação.
- **Dependem da resposta:** integração externa, modelo de álbum, experiência
  de busca, tratamento de falhas, capas e deduplicação. Nenhuma integração é
  presumida como existente ou validada.

## 8. Implicações necessárias das regras confirmadas

Estas são consequências técnicas necessárias para cumprir as regras já
confirmadas; não são novas escolhas de produto:

- **Não enviar dados ocultos ao cliente:** antes da liberação correspondente,
  respostas da API ao navegador não devem conter autoria de indicações,
  avaliações de outras pessoas, nem ranking. Ocultar apenas elementos na
  interface não satisfaz RN-003 a RN-005.
- **Aplicar autorização no servidor:** a leitura de dados deve respeitar
  identidade do participante e estado da rodada. A filtragem precisa ocorrer
  antes de serializar a resposta, não apenas no cliente.
- **Controlar a transição de revelação:** a API deve impedir revelação de
  álbuns antes de todas as indicações previstas estarem concluídas (RN-002).
  A definição de “previstos” e mudanças na lista dependem de DP-007/008.
- **Separar estados de visibilidade:** revelação de álbuns, revelação de
  autores e liberação de avaliações/ranking não podem ser tratadas como um
  único evento se isso antecipar informação vedada por RN-003 a RN-005.
- **Preservar consulta à própria avaliação:** antes do encerramento, um
  participante pode consultar sua própria nota, sem receber notas de terceiros
  (RN-005).
- **Calcular/liberar ranking somente no momento permitido:** o ranking não
  deve ser disponibilizado antes do encerramento (RN-005 e RN-007). Fórmula e
  elegibilidade continuam pendentes.
- **Não exigir conta de streaming nem monitoramento automático:** a busca por
  álbum deve ser compatível com RN-008; a ausência de monitoramento Spotify
  decorre de RN-009. Isso não decide se haverá confirmação manual (DP-004).
- **Persistência e integridade:** para manter uma indicação por participante
  por rodada (RN-001), o sistema deverá impedir duplicidade dessa relação.
  A identidade de “álbum igual” entre registros é uma decisão separada
  (DP-002/013).

## 9. Fluxo conceitual da rodada

O fluxo separa permissões e visibilidade já confirmadas de pontos ainda não
decididos. “Pode” descreve comportamento esperado, não funcionalidade
implementada. O prazo concreto e o efeito de seu vencimento permanecem
pendentes em DP-006/007/010/011.

| Etapa | Quem executa a ação | O que cada participante pode consultar | O que permanece oculto | Condição para avançar | Efeito dos prazos |
|---|---|---|---|---|---|
| Preparação | O organizador prepara a rodada; quem pode criá-la/publicá-la e suas permissões administrativas ainda precisam ser definidas. | Membros consultam as informações do grupo a que têm acesso; participantes consultam as informações da rodada que lhes forem apresentadas. | Ainda não há indicações reveladas. A visibilidade de rascunhos não foi definida. | Rodada preparada com tema, participantes e prazo(s); condições de publicação não foram confirmadas. | Prazo único ou prazos separados, fuso e vencimento dependem de DP-006. |
| Indicação | Cada participante previsto registra uma indicação (RN-001). | Pode buscar no catálogo sem saber quais álbuns os demais escolheram. | Indicações alheias, inclusive em consultas individuais à API. | Todos os participantes previstos concluíram suas indicações (RN-002). | O vencimento não libera os álbuns enquanto faltar uma indicação prevista. Atrasos, mudanças na lista e edição dependem de DP-006 a DP-009. |
| Revelação dos álbuns | O sistema torna os álbuns visíveis após satisfazer a condição de RN-002; não há regra confirmada sobre ação manual de organizador. | Participantes da rodada podem consultar os álbuns revelados. | Autores das indicações, notas dos demais e ranking continuam ocultos (RN-003 a RN-005). | A conclusão das indicações permite revelar; as regras sobre participantes que entram/saem dependem de DP-008. | O prazo de indicação e as consequências do vencimento dependem de DP-006/007. |
| Avaliação | Participantes avaliam conforme a elegibilidade ainda a definir. | Cada pessoa pode consultar sua própria avaliação (RN-005). Pode consultar os álbuns revelados. | Avaliações dos demais e ranking permanecem ocultos até o encerramento (RN-005); autoria da indicação também permanece oculta (RN-003). | Critérios de conclusão da etapa, avaliações ausentes e encerramento dependem de DP-006/010/011. Autoavaliação, intervalos, confirmação de escuta e comentários dependem de DP-001/003/004/005. | Prazo(s), fuso e avaliações atrasadas dependem de DP-006/007/011. Edição depende de DP-009. |
| Encerramento | A condição automática ou a autoridade para encerramento manual não está decidida. | Antes do encerramento aplicam-se as restrições acima; após ele, autores e avaliações dos demais podem ser consultados conforme RN-004/005. | Depois do encerramento, as ocultações previstas em RN-004/005 deixam de se aplicar. Regras de visibilidade de comentários, se houver, dependem de DP-005. | Condições de encerramento dependem de DP-010; política para ausências depende de DP-007/011. | Prazo e encerramento antecipado dependem de DP-006/010. |
| Resultados e histórico | O sistema calcula o ranking depois do encerramento (RN-007); não há papel manual confirmado para alterar resultados. | Participantes podem consultar autores, avaliações liberadas e ranking após encerramento. | Não há ocultação pós-encerramento confirmada para esses dados; acesso de não participantes e retenção do histórico não foram especificados. | Ranking baseado nas avaliações, com fórmula/elegibilidade ainda pendentes (DP-001/011/012). | O prazo pode influenciar quem conclui e quais avaliações são elegíveis; política depende de DP-006/007/011. |

## 10. Impacto nas issues POC-05 a POC-13

Não há arquivos de issues, títulos ou critérios de aceite de POC-05 a POC-13
neste repositório. Assim, não é possível verificar a correspondência exata de
cada identificador com uma funcionalidade específica. A revisão abaixo é um
mapa de dependências por área, não uma afirmação sobre o conteúdo atual das
issues. Ao consultar os textos das issues, aplicar estes ajustes às issues
responsáveis pelas áreas indicadas:

| Área coberta pelas issues POC-05 a POC-13 | Ajustes necessários nos critérios |
|---|---|
| Grupos e membros | Distinguir membro do grupo de participante de rodada; não assumir que todo membro participa de todas as rodadas. Definir permissões do organizador separadamente. |
| Catálogo e busca | Exigir busca de álbuns por API sem conta de streaming (RN-008), sem afirmar provedor implementado. MusicBrainz/Cover Art Archive são apenas candidatos técnicos. Cadastro manual e identidade/deduplicação de álbuns continuam pendentes (DP-002/013). |
| Criação e gestão de rodadas | Cobrir tema, lista de participantes e prazo(s), sem fixar fuso, edição da lista ou transições por atraso antes de DP-006 a DP-008. |
| Indicações e revelação | Cobrir uma indicação por participante (RN-001), bloqueio da revelação até todos os previstos indicarem (RN-002) e sigilo da autoria até encerramento (RN-003/004). Regras de duplicata e edição seguem DP-002/009. |
| Avaliações | Cobrir escala de 0 a 5, consulta à própria avaliação e sigilo das avaliações alheias/ranking antes do encerramento (RN-005/006). Não fixar incrementos, autoavaliação, comentários, escuta manual ou ausências enquanto DP-001/003/004/005/011 estiverem abertas. |
| Encerramento e ranking | Não expor autoria, avaliações alheias ou ranking antes do encerramento; calcular ranking somente depois (RN-004/005/007). A condição de encerramento, elegibilidade, fórmula e desempate dependem de DP-006/007/010/011/012. |
| Histórico e acesso | Definir explicitamente quem pode consultar dados após o encerramento e por quanto tempo; isso ainda não foi decidido. Aplicar autorização no servidor e não enviar dados ocultos em respostas da API antes da liberação. |

**Decisões fornecidas nesta revisão:** nenhuma incorporada, pois DP-001 e DP-002
contêm apenas marcadores sem opção escolhida, e DP-003 foi explicitamente
mantida pendente. As regras RN-001 a RN-009 não foram alteradas. Os critérios
de aceite acima descrevem comportamento esperado e não comprovam implementação.

## 11. Critérios para concluir a POC-01

- Critério de entrega: versionar `docs/poc/regras-de-negocio.md`. Na revisão
  documental o arquivo ainda não estava rastreado pelo Git.

**Critérios de conteúdo atendidos nesta revisão:**

- O objetivo, conceitos, escopo e regras confirmadas RN-001 a RN-009 estão
  registrados sem alterar seu sentido.
- Propostas não aprovadas estão identificadas como propostas, sem serem
  apresentadas como comportamento existente ou compromisso de implementação.
- Todas as decisões pendentes têm identificador DP, pergunta objetiva,
  opções, recomendação fundamentada, consequências e funcionalidades
  dependentes.
- As implicações técnicas necessárias às regras confirmadas estão separadas
  de escolhas de produto ainda abertas.
- O fluxo conceitual demonstra a sequência de indicação, revelação,
  avaliação e encerramento e explicita suas dependências.
- O estado real do repositório está descrito sem presumir que existam
  cadastro, banco de dados, regras implementadas ou integrações.
- Pendências permanecem em aberto até decisão explícita dos responsáveis pelo
  produto; a aprovação deste documento não significa aprovação automática
  das recomendações.

## 12. Trabalho que pode avançar em paralelo

Enquanto as decisões de produto são discutidas, podem avançar atividades que
não as fixem: levantamento de requisitos e riscos dos provedores de catálogo,
protótipos sem compromisso de comportamento, desenho de controle de acesso
compatível com as regras de sigilo e experimentos isolados de busca por API.
Modelos finais, cálculo do ranking, estados de rodada e fluxos de
indicação/avaliação devem aguardar as decisões de que dependem.

## 13. Revisão dos cenários

Leitura da especificação, sem execução da aplicação. Uma recomendação nas
DP não determina o resultado de um cenário.

| # | Cenário | Comportamento sustentado pelas regras | Decisão ainda necessária |
|---|---|---|---|
| 1 | Todos indicam normalmente | Com uma indicação de cada participante previsto, os álbuns são revelados. Os autores continuam ocultos aos demais até o encerramento (RN-001 a RN-004). | Nenhuma para esse fluxo, com lista estável e álbuns distintos. |
| 2 | Falta indicação no prazo | Se a pessoa continua prevista, sua ausência impede a revelação (RN-002). Vencer o prazo não equivale a indicar. | DP-006 a DP-008: qual prazo vale, como tratar o atraso e se a lista pode mudar. |
| 3 | Duas pessoas indicam o mesmo álbum | RN-001 limita indicações por pessoa, não por álbum. RN-002 impede que a resposta a uma pessoa denuncie a escolha da outra antes da revelação. | DP-002: tratamento da repetição e identidade do álbum; consolidar em uma entrada é proposta. |
| 4 | Duas indicações simultâneas | Com álbuns distintos, cada indicação concluída conta para seu autor. Se forem as duas últimas, os álbuns ficam visíveis após ambas; se ainda faltar alguém, continuam ocultos. A ordem de chegada não altera esse resultado (RN-001 a RN-003). | Nenhuma escolha de produto para a simultaneidade; garantir um único estado consistente é questão de implementação. |
| 5 | Edição de indicação após revelação | A revelação mantém a autoria oculta aos demais; não concede nem revoga permissão de edição (RN-003 e RN-004). | DP-009: aceitar ou recusar a alteração e, se aceita, como tratar avaliações já feitas. |
| 6 | Participante avalia o álbum que indicou | As regras da escala e da consulta à própria nota se aplicam a uma avaliação registrada (RN-005 e RN-006). RN-007 não define o peso dessa nota. | DP-001: distinguir poder registrar a autoavaliação de ela contar ou não para o ranking. |
| 7 | Nota zero | Zero estrela é uma nota válida e expressa; não é ausência de avaliação (RN-005 e RN-006). | Nenhuma para a validade de zero. DP-003 trata dos intervalos; a elegibilidade no ranking continua em aberto. |
| 8 | Falta avaliação de um álbum | Não há nota atribuída por essa pessoa para esse álbum. RN-006 não transforma a ausência em zero; RN-007 não fixa denominador. | DP-010 e DP-011: se a falta impede encerrar e qual seu efeito na apuração. |
| 9 | Dois álbuns com a mesma média | Só há ranking disponível após encerramento (RN-005 e RN-007). Médias iguais não determinam as posições: nem a média é fórmula aprovada. | DP-012: fórmula, precisão e tratamento de empates. |
| 10 | Entrada ou saída do grupo durante a rodada | Membro e participante são papéis distintos. RN-002 considera a lista da rodada; não há regra que a sincronize automaticamente com o grupo. O sigilo continua valendo (RN-002 a RN-005). | DP-008: efeitos na lista, no acesso e nas contribuições já registradas; DP-007 se ficar faltando uma indicação. |
| 11 | Consulta direta à API | A resposta ao participante não entrega indicações alheias antes da revelação, nem autores alheios, notas de terceiros ou ranking antes do encerramento. A própria avaliação continua consultável (RN-002 a RN-005). | Nenhuma para o sigilo; código de resposta e formato não são regras de negócio. |
| 12 | Encerramento com avaliações pendentes | Não há regra autorizando ou proibindo esse encerramento. Se ocorrer validamente, aplicam-se a revelação de autoria e notas e a disponibilização do ranking (RN-004, RN-005 e RN-007). | DP-007, DP-010 e DP-011: condição de encerramento e tratamento das ausências; DP-012 para apurar o resultado. |
| 13 | Alteração de nota após encerramento | RN-005 e RN-007 tratam da consulta aos resultados, não da possibilidade de reescrita. Não se pode especificar sucesso nem rejeição. | DP-009: limite de edição e, se aceita, efeito sobre ranking e histórico. |
| 14 | Servidor indisponível durante mudança de prazo | Ao voltar, a rodada continua sujeita às condições de revelação e sigilo (RN-002 a RN-005). Nenhuma RN decide se o prazo anterior ou o novo vale, nem se um vencimento durante a falha muda a etapa. | Lacuna em DP-006, DP-007 e DP-010: quando a alteração passa a valer, como tratar ações afetadas e como retomar a etapa. Não se presume prorrogação nem encerramento automático. |

**Conclusão:** RN-001 a RN-009 foram preservadas. Nenhuma proposta passou a
regra, inclusive cadastro manual, botão “Ouvi” e integração com provedores
específicos. Nenhum dos cenários exige ampliar o escopo da PoC. As pendências
bloqueiam as escolhas correspondentes de implementação, não a revisão desta
especificação. A próxima frente técnica possível é avaliar a busca de catálogo
sem conta de streaming (RN-008), para subsidiar DP-013.
