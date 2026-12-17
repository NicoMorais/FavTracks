# Regras de negócio da primeira PoC

**Status:** regras de produto consolidadas conforme decisões registradas abaixo.
A escolha do provedor de busca por API depende de validação técnica. Este
documento especifica comportamento esperado; não atesta implementação.

## 1. Objetivo da PoC

Validar, com um grupo pequeno de aproximadamente 6 a 10 amigos, clubes de
escuta organizados em rodadas temáticas. Cada rodada reúne participantes,
indicações de álbuns, avaliações e um prazo. A experiência deve permitir que
as pessoas descubram e avaliem álbuns sem revelar antecipadamente quem os
indicou nem as avaliações dos demais.

## 2. Estado atual do repositório

No estado verificado nesta revisão, os arquivos rastreados são `README.md` e
`docs/poc/regras-de-negocio.md`. O README descreve brevemente a ideia do
FavTracks. Não há arquivos de solução/projeto C#, código-fonte, testes ou
arquivos de dependências; portanto, não é possível confirmar tecnologias,
versões ou funcionalidades implementadas. Há um diretório local `.vs/`, mas
sua presença não comprova que exista um projeto C#.

Não há `AGENTS.md` aplicável nem convenção de documentação identificável no
repositório. Este arquivo estabelece a documentação inicial da PoC.

## 3. Conceitos básicos

- **Grupo:** espaço permanente que reúne membros.
- **Rodada:** atividade de um grupo, com tema, participantes, indicações,
  avaliações e prazo.
- **Participante previsto:** pessoa incluída na rodada antes de suas
  indicações serem consideradas completas. A lista fica fixa após o início
  das indicações (RN-010, decisão DP-008).
- **Indicação:** álbum associado a uma rodada por um participante.
- **Avaliação:** nota atribuída a um álbum indicado por um participante.
- **Crítica:** texto opcional associado a uma avaliação.
- **Encerramento:** transição da rodada para o estado em que autores,
  avaliações dos demais e ranking podem ser revelados conforme as regras.
- **Nota pessoal:** nota atual de um usuário da plataforma para um álbum,
  distinta das notas preservadas nos resultados históricos de cada rodada.

### Papéis e relações

Os termos abaixo identificam relações distintas. A especificação não presume
que tenham permissões administrativas já definidas:

- **Membro do grupo:** pessoa que pertence ao espaço permanente do grupo.
  Ser membro, por si só, não significa participar de todas as rodadas.
- **Participante de uma rodada:** membro (ou pessoa admitida segundo uma
  política ainda a definir) incluído na lista daquela rodada. A lista fica
  fixa após o início das indicações (RN-010).
- **Autor de uma indicação:** participante que registrou uma indicação
  específica. Essa identidade é informação protegida até o encerramento
  (RN-003 e RN-004).
- **Autor de uma avaliação:** participante que registrou uma avaliação
  específica. Sua própria avaliação pode ser consultada por ele; as avaliações
  dos demais permanecem ocultas até o encerramento (RN-005, RN-014). Após o
  encerramento, notas e críticas são assinadas (RN-015).
- **Organizador:** pessoa que prepara ou coordena uma rodada. O conceito é
  usado para descrever a preparação, mas as permissões administrativas não
  foram especificadas.

## 4. Escopo

### Dentro do escopo

- Grupos com membros e rodadas temáticas.
- Uma indicação por participante em cada rodada (RN-001).
- Revelação coordenada de álbuns e anonimato de seus autores até o
  encerramento (RN-002 a RN-004).
- Avaliações em escala de 0 a 5 estrelas e consulta individual à própria
  avaliação antes do encerramento (RN-005, RN-006, RN-013).
- Ranking automático por média aritmética após encerramento (RN-007,
  RN-012).
- Busca de álbuns por API para apoiar indicações, sem exigir conta em serviço
  de streaming, com cadastro manual de contingência (RN-008, RN-016).
- Crítica opcional, confirmação manual de escuta e médias gerais pessoais
  e edição conforme RN-013 a RN-019.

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
  álbum por rodada (DP-002, DP-008).
  - **Aceite:** Dado que uma pessoa está incluída como participante de uma
    rodada, quando registra uma indicação para essa rodada, então essa
    indicação conta como a única indicação dessa pessoa na rodada.
- **RN-002 — Revelação após indicações:** os álbuns indicados só são
  revelados ao grupo depois que todos os participantes previstos concluírem
  suas indicações. O prazo, por si só, nunca libera indicações alheias
  (DP-006, DP-007).
  - **Aceite:** Dado que há ao menos um participante previsto que ainda não
    concluiu sua indicação, quando outro participante consulta os álbuns da
    rodada, então a lista de álbuns indicados ainda não é revelada ao grupo.
  - **Aceite:** Dado que todos os participantes previstos concluíram suas
    indicações, quando o grupo consulta a rodada, então vê cada álbum indicado
    uma única vez, sem a identidade de quem o indicou (DP-002).
  - **Aceite:** Dado que ainda falta uma indicação prevista, quando vence o
    prazo ou alguém consulta a rodada pela interface ou API, então nenhuma
    indicação alheia é revelada, nem se denuncia que há repetição (DP-002,
    DP-007).
- **RN-003 — Autoria anônima durante a rodada:** após a revelação dos álbuns,
  a identidade de todos que indicaram cada álbum continua oculta aos demais
  participantes até o encerramento (DP-002).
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
  sua própria avaliação. A nota de quem indicou também é permitida e entra no
  resultado da rodada (DP-001).
  - **Aceite:** Dado que um participante registrou uma avaliação e a rodada
    ainda não foi encerrada, quando consulta suas avaliações, então pode
    consultar a própria nota e não recebe notas de outros participantes nem
    ranking.
  - **Aceite:** Dado que a rodada ainda não foi encerrada, quando qualquer
    participante consulta os resultados, então as notas dos demais e o ranking
    não são expostos.
  - **Aceite:** Dado que a rodada foi encerrada, quando um usuário da
    plataforma consulta os resultados, então vê os autores de todas as
    indicações, inclusive todos os autores de uma entrada consolidada.
- **RN-006 — Escala de notas:** a avaliação utiliza uma escala de 0 a 5
  estrelas, em incrementos de 0,5 (DP-003).
  - **Aceite:** Dado que um participante está registrando uma avaliação,
    quando escolhe uma nota, então o valor deve ser 0, 0,5, 1,0, ..., 5,0.
- **RN-007 — Ranking após encerramento:** após o encerramento, haverá ranking
  automático baseado na média aritmética das notas efetivamente dadas para
  cada álbum, incluindo notas de seus autores. O resultado apresenta a
  quantidade de notas; empates são mantidos (DP-001, DP-011, DP-012).
  - **Aceite:** Dado que a rodada foi encerrada e existem avaliações
    válidas para os álbuns, quando os resultados são consultados,
    então cada álbum é ordenado pela média aritmética não arredondada, exibe
    essa média com duas casas e a quantidade de notas; médias iguais permanecem
    empatadas.
- **RN-008 — Busca de álbuns:** a PoC deve oferecer busca de álbuns por API
  para facilitar as indicações. Não é obrigatório possuir conta em streaming.
  Se a busca não encontrar o álbum, o participante pode cadastrá-lo
  manualmente, informando ao menos título e artista (DP-013).
  - **Aceite:** Dado que um participante prepara uma indicação, quando
    pesquisa um álbum, então a PoC oferece busca de álbuns por API sem exigir
    conta em serviço de streaming. Este critério não afirma que a integração
    exista hoje nem escolhe um provedor.
- **RN-009 — Sem monitoramento automático:** o monitoramento automático de
  escuta pelo Spotify está fora da primeira PoC.
  - **Aceite:** Dado que uma rodada está em andamento, quando um participante
    ouve um álbum no Spotify, então a PoC não monitora essa escuta
    automaticamente; a confirmação requerida é manual, conforme RN-013.

- **RN-010 — Lista fixa de participantes:** após o início da etapa de
  indicações, a lista de participantes da rodada não muda (DP-008).
  - **Aceite:** Dado que a etapa de indicações começou, quando um membro entra
    ou sai do grupo, então a lista e a contagem de participantes da rodada não
    mudam.
- **RN-011 — Prazos:** a rodada tem prazo para indicações e prazo para
  avaliações, definidos em sua criação e apresentados no horário de Brasília
  (DP-006). O organizador pode antecipar ou prorrogar esses prazos após a
  criação, avisando o grupo (opção 11C).
  - **Aceite:** Dado que a rodada é criada, quando seus prazos são exibidos,
    então os prazos de indicação e avaliação aparecem no horário de Brasília.
  - **Aceite:** Dado que a rodada já foi criada, quando o organizador antecipa
    ou prorroga um prazo, então a página da rodada mostra o prazo anterior,
    o novo prazo e o horário da alteração.
  - **Aceite:** Dado que e-mail e/ou Discord estão configurados para o grupo,
    quando o organizador altera um prazo, então o sistema tenta enviar o aviso
    por cada canal configurado de forma independente; a ausência de um canal
    não impede o outro.
  - **Aceite:** Dado que o prazo foi alterado, quando o envio de um aviso
    falha, então a alteração continua válida e a falha fica registrada para o
    organizador verificar.
- **RN-012 — Conclusão e encerramento:** a rodada espera participantes que não
  concluíram indicações ou avaliações; o vencimento isolado não revela álbuns
  nem encerra a rodada. Encerra assim que todos concluírem a avaliação de
  todos os álbuns; não encerra automaticamente por prazo (DP-007, DP-010).
  - **Aceite:** Dado que uma pessoa prevista não indicou ou não concluiu todas
    as avaliações, quando vence o prazo, então a rodada continua aguardando e
    permanece na etapa corrente.
  - **Aceite:** Dado que todos os participantes avaliaram todos os álbuns,
    quando a última avaliação é concluída, então a rodada encerra.
- **RN-013 — Confirmação manual de escuta:** antes de avaliar cada álbum, o
  participante deve marcar “Ouvi o álbum” (DP-004, DP-005).
  - **Aceite:** Dado que o participante ainda não marcou “Ouvi o álbum” para
    um álbum, quando tenta avaliá-lo, então não pode enviar nota ou crítica.
- **RN-014 — Avaliação e crítica:** após confirmar escuta, o participante
  pode avaliar cada entrada de álbum uma vez, dando nota e escrevendo crítica
  opcional. Nota e crítica de terceiros permanecem ocultas até o encerramento
  (DP-002, DP-005).
  - **Aceite:** Dado que marcou “Ouvi o álbum”, quando avalia, então pode
    informar uma nota válida e uma crítica opcional para aquela entrada; não
    cria avaliações duplicadas para o mesmo participante/álbum e, antes do
    encerramento, não vê avaliações alheias.
- **RN-015 — Resultados públicos e assinados:** após o encerramento, qualquer
  usuário da plataforma pode consultar os resultados da rodada; notas e
  críticas exibem seus autores (DP-014). Isso não cria perfis públicos
  completos de críticas.
  - **Aceite:** Dado que a rodada foi encerrada, quando qualquer usuário da
    plataforma consulta seus resultados, então vê notas e críticas assinadas.
- **RN-016 — Cadastro manual de álbum:** quando a busca por API não encontra
  um álbum, o participante pode cadastrá-lo com, no mínimo, título e artista
  (DP-013).
  - **Aceite:** Dado que a busca por API não encontrou o álbum, quando o
    participante o cadastra manualmente, então pode prosseguir informando
    título e artista.
- **RN-017 — Média geral pessoal:** cada usuário tem uma nota pessoal atual
  por álbum. A nota dada em uma rodada cria ou substitui essa nota pessoal; a
  média geral do álbum é a média aritmética das notas pessoais atuais, uma
  por usuário com nota para aquele álbum. A contribuição oriunda da rodada só
  se torna pública após o encerramento (DP-014).
  - **Aceite:** Dado que o usuário já tem uma nota pessoal para o álbum,
    quando uma nova nota de rodada é publicada ao encerrar, então a nova nota
    substitui a anterior na contribuição desse usuário à média geral.
  - **Aceite:** Dado que a rodada ainda não encerrou, quando a nota da rodada
    é registrada, então sua contribuição não altera a média geral visível.
  - **Aceite:** Dado que usuários têm notas pessoais atuais para um álbum,
    quando a média geral é calculada, então é a média aritmética dessas notas,
    contando uma nota por usuário para o álbum.
  - **Aceite:** Dado que uma rodada registrou uma nova nota pessoal, quando a
    rodada ainda não encerrou, então essa contribuição não é pública; quando
    encerra, então substitui a nota pessoal anterior do mesmo usuário e álbum
    e passa a compor a média geral.
- **RN-018 — Resultado histórico imutável:** resultados de uma rodada
  encerrada mantêm as notas daquela ocasião e não mudam quando a nota pessoal
  do álbum é atualizada posteriormente (DP-014).
  - **Aceite:** Dado que a rodada encerrou e depois a nota pessoal foi
    atualizada, quando alguém consulta os resultados históricos, então as
    notas e a média daquela rodada permanecem iguais.
- **RN-019 — Edição de indicação e avaliação:** a indicação pode ser alterada
  antes de o participante confirmar seu envio. Nota e crítica podem ser
  alteradas até o encerramento da rodada (DP-009).
  - **Aceite:** Dado que o participante ainda não confirmou o envio da
    indicação, quando a altera, então a versão alterada é a indicação enviada.
  - **Aceite:** Dado que a rodada ainda não encerrou, quando o autor altera
    sua nota ou crítica, então a nova versão substitui a anterior na rodada.
  - **Aceite:** Dado que a rodada encerrou, quando o autor tenta alterar nota
    ou crítica, então a alteração não muda o resultado histórico encerrado.

## 6. Proposta técnica ainda não aprovada

- A seleção do provedor da API de catálogo continua sujeita a validação
  técnica. MusicBrainz e Cover Art Archive são candidatos, não integrações
  implementadas ou validadas.
- E-mail e Discord são canais de aviso aprovados como comportamento de
  produto, mas suas integrações e configurações ainda não foram verificadas
  como implementadas. O sistema deve tentar os canais configurados
  independentemente e registrar falhas, sem desfazer a alteração do prazo.

Cadastro manual quando a busca não encontra o álbum foi aprovado em DP-013 e
está registrado em RN-008/RN-016; não é mais proposta.

## 7. Registro das decisões

As regras abaixo registram as decisões do responsável pelo produto. DP-001 a
DP-012 e DP-014 estão resolvidas e incorporadas; DP-013 está resolvida quanto
ao cadastro manual, mas a escolha do provedor permanece em validação técnica.
O registro anterior de respostas incompletas foi substituído; nenhuma resposta
sem conteúdo decisório foi tratada como aprovação.

| Identificador | Decisão incorporada | Regra(s) resultante(s) |
|---|---|---|
| DP-001 | Autor da indicação pode avaliar; sua nota entra na média/ranking da rodada. | RN-005, RN-007 |
| DP-002 | Álbum repetido aparece uma vez; cada participante avalia uma vez; todos autores são revelados no encerramento; antes da revelação, UI/API não denunciam repetição. | RN-002, RN-003, RN-004, RN-007 |
| DP-003 | Notas individuais de 0 a 5, incrementos de 0,5; exibição das médias com duas casas; sem arredondamento antes de cálculo/ordenação. | RN-006, RN-007 |
| DP-004 | Confirmação manual “Ouvi o álbum” antes de cada avaliação. | RN-009, RN-013 |
| DP-005 | Após confirmar escuta, nota e crítica opcional; avaliações/críticas alheias reveladas no encerramento. | RN-013, RN-014 |
| DP-006, opção 11C | Prazos separados para indicações e avaliações, definidos na criação e apresentados no horário de Brasília; organizador pode antecipar/prorrogar após criação. A página mostra prazo anterior, novo prazo e horário da alteração; avisos são enviados por e-mail e Discord quando configurados, independentemente; falha de envio não desfaz a alteração e fica registrada para o organizador. | RN-011 |
| DP-007 | Se faltar indicação ou avaliação no prazo, a rodada espera; prazo isolado não revela nem encerra. | RN-002, RN-012 |
| DP-008 | Participantes fixos após início da etapa de indicações. | RN-001, RN-010 |
| DP-009 | Indicação alterável antes de confirmar envio; nota/crítica alteráveis até encerrar. | RN-019 |
| DP-010 | Encerra quando todos avaliam todos os álbuns; não encerra automaticamente por prazo. | RN-012 |
| DP-011 e DP-012 | Média aritmética das notas dadas, incluindo autores; apresentar quantidade de notas e manter empates. | RN-007 |
| DP-013 | Cadastro manual com título e artista quando API não encontra; provedor sujeito à validação técnica. | RN-008, RN-016 |
| DP-014 (decisão complementar): resultados e médias gerais | Resultados encerrados visíveis a qualquer usuário; notas/críticas assinadas; uma nota pessoal atual por usuário/álbum; atualização após encerramento; histórico da rodada imutável. | RN-015, RN-017, RN-018 |

## 7.1 Ambiguidades residuais

Estas são lacunas específicas que ainda podem afetar a especificação de
comportamento; não são decisões tomadas:

- **Identidade de “mesmo álbum” (DP-002):** critérios para equivalência entre
  registros do catálogo e cadastros manuais (por exemplo, edições distintas,
  relançamentos ou metadados divergentes) não foram definidos. Sem identidade
  consistente, não se pode determinar quando consolidar indicações.
- **Provedor da API (DP-013):** a escolha continua dependente de validação
  técnica. Isso não altera o comportamento de contingência já aprovado.

Permissões para criação/publicação da rodada, notificações e duração da
retenção histórica não foram especificadas. A indicação enviada não é editável
segundo DP-009; apenas alterações antes da confirmação são permitidas.

**Detalhe pendente:** a decisão define os canais e o comportamento dos avisos,
mas não define a experiência técnica de configuração desses canais no grupo.
Não se presume integração de e-mail ou Discord já implementada.

## 8. Implicações necessárias e separação das notas

Estas consequências são necessárias para cumprir as regras, não novas escolhas
funcionais:

- A API deve filtrar dados por identidade e estado da rodada antes de
  serializar a resposta. Esconder elementos apenas na interface não satisfaz
  RN-002 a RN-005, RN-014 ou RN-015.
- Antes da revelação, não enviar álbuns, autores ou sinais que denunciem
  indicações repetidas. Após a revelação, retornar um álbum consolidado por
  identidade, sem autores; no encerramento, revelar todos os autores (RN-002 a
  RN-004, DP-002).
- Manter separadas as avaliações da rodada e a nota pessoal atual do usuário.
  A avaliação da rodada é um registro do episódio e entra na média/ranking da
  rodada; ao encerrar, sua contribuição atualiza a nota pessoal e a média geral.
  Atualizações futuras da nota pessoal não reescrevem resultados históricos
  (RN-007, RN-017, RN-018).
- A média e ordenação da rodada usam valores não arredondados; somente a
  apresentação formata a média com duas casas. Apresentar também o número de
  notas efetivamente dadas. Não sintetizar nota para avaliação ausente
  (RN-007).
- Não exigir conta de streaming nem inferir escuta por integração: a
  confirmação de escuta é manual (RN-008, RN-009, RN-013).
- Indicação enviada é estável após confirmação; notas/críticas são editáveis
  até o encerramento. Ao encerrar, preservar valores daquela rodada (RN-019,
  RN-018).

## 9. Fluxo conceitual da rodada

Comportamento esperado, não evidência de implementação. Os dois prazos são
configurados na criação e exibidos no horário de Brasília. Ultrapassar qualquer
prazo não libera nem encerra uma etapa; a rodada espera a pessoa que falta.

| Etapa | Quem executa | O que participantes podem consultar | O que fica oculto | Condição para avançar | Efeito do prazo |
|---|---|---|---|---|---|
| Preparação | Organizador prepara rodada e define participantes, prazo de indicações e prazo de avaliações. Permissões para criar/publicar não estão definidas. | Membros consultam informações do grupo; acesso a rascunhos não está definido. | Indicações ainda não existem/revelam-se. | Início da etapa de indicações fixa a lista (RN-010). | Ambos os prazos são definidos na criação e apresentados em horário de Brasília. Depois, o organizador pode antecipar ou prorrogar; a página registra prazo anterior, novo prazo e horário da mudança, e os avisos seguem RN-011. Falhas de envio não desfazem a mudança. |
| Indicação | Cada participante da lista envia uma indicação; pode editar antes de confirmar o envio (RN-001, RN-019). | Pode consultar tema, prazo e buscar/cadastrar um álbum. Pode consultar sua própria indicação antes do envio; não recebe escolhas alheias pela UI/API. | Álbuns e autores alheios; sinais de repetição, inclusive contagens que revelem duplicatas. | Todas as indicações da lista foram confirmadas. | Se alguém não indicar no prazo, a rodada espera por essa pessoa; como a rodada só avança após a indicação, deve poder completá-la depois do prazo. O vencimento não revela conteúdo (RN-002, RN-012). |
| Revelação | Sistema disponibiliza os álbuns após a última indicação prevista; cada participante avalia a entrada consolidada uma vez. | Participantes veem cada álbum uma vez. | Autores, notas, críticas e ranking até o encerramento. | Avaliação dos álbuns fica disponível após revelação. | O prazo de indicações vencido não altera a condição já satisfeita nem libera conteúdo antes dela. |
| Avaliação | Cada participante marca “Ouvi o álbum” e registra nota; crítica é opcional. Nota/crítica podem ser editadas até encerrar (RN-013, RN-014, RN-019). | A própria nota/crítica e álbuns revelados; não recebe notas/críticas alheias ou ranking. | Avaliações dos demais, seus autores e ranking. | Cada participante concluiu a avaliação de todos os álbuns. | Se alguém não conclui no prazo de avaliação, a rodada espera por essa pessoa; pode concluir depois do prazo. O vencimento isolado não encerra (RN-012). |
| Encerramento | Ocorre automaticamente quando todos os participantes avaliaram todos os álbuns (RN-012). | Antes: somente a própria avaliação. Depois: qualquer usuário da plataforma pode consultar resultados assinados. | Nenhuma das informações de rodada listadas permanece oculta após encerramento; segredos de autenticação continuam fora do escopo deste documento. | Todas as avaliações completas; prazo não é condição suficiente. | Nenhum encerramento automático por vencimento. |
| Publicação dos resultados e média geral | Sistema publica resultados da rodada e atualiza a contribuição pessoal do autor de cada nota (RN-015, RN-017, RN-018). | Qualquer usuário vê notas/críticas assinadas, médias da rodada e quantidade de notas. Média geral é a média aritmética de uma nota pessoal atual por usuário com nota para o álbum. | Contribuição da rodada à média geral antes de encerrar. | Encerramento da rodada publica sua contribuição à média geral, substituindo a nota pessoal anterior do mesmo usuário/álbum; resultados históricos da rodada permanecem imutáveis. | Vencimento não antecipa a publicação; depende do encerramento efetivo. |

## 10. Impacto nas issues POC-05 a POC-13

Os textos dessas issues não estão no repositório; a correspondência exata por
número não pôde ser conferida. Aplicar os critérios abaixo às issues das áreas
correspondentes, sem inferir títulos não disponíveis:

| Área | Critérios que devem refletir as decisões |
|---|---|
| Grupos/membros e participantes | Separar membro de participante; lista fica fixa ao iniciar indicações (RN-010). Entrada/saída não altera participação já fixada, mas acesso posterior se a pessoa sair do grupo precisa de definição. |
| Catálogo/indicações | Busca via API sem conta de streaming; cadastro manual com título e artista se não encontrar (RN-008, RN-016). Escolher provedor só após validação. Consolidar álbum repetido, não revelar duplicata antes dos álbuns e revelar todos os autores no encerramento (RN-002 a RN-004). Critério de identidade de álbum segue pendente. |
| Rodadas/prazos | Configurar prazo de indicações e de avaliações na criação, exibir em horário de Brasília; organizador pode antecipar/prorrogar após criação; página mostra prazo anterior, novo prazo e horário da mudança; enviar aviso por e-mail/Discord se configurados, de modo independente; falha não desfaz a mudança e fica registrada para o organizador (RN-011). Não liberar etapa por mero vencimento; aceitar conclusão tardia e aguardar a pessoa; não alterar lista após início das indicações (RN-010 a RN-012). Integrações de envio não são presumidas implementadas. |
| Avaliações | Exigir confirmação manual por álbum; nota 0–5 de 0,5 em 0,5; crítica opcional; incluir autoavaliação; permitir edição até encerramento; ocultar avaliações alheias até lá (RN-005, RN-006, RN-013, RN-014, RN-019). |
| Encerramento/ranking | Encerrar quando todos avaliarem todos os álbuns, nunca só por prazo; média aritmética de notas dadas, contagem de notas, sem arredondar antes de ordenar, duas casas na exibição, manter empates (RN-007, RN-012). |
| Acesso/histórico/média geral | Após encerrar, qualquer usuário pode ver resultados assinados. Média geral é aritmética das notas pessoais atuais, uma por usuário/álbum; publicar contribuição apenas no encerramento; preservar snapshot da rodada (RN-015, RN-017, RN-018). Filtrar no servidor e não enviar dados ocultos antes da liberação. |

## 11. Critérios para concluir a POC-01

- Especificação versionada em `docs/poc/regras-de-negocio.md`.
- Objetivo, conceitos, escopo e regras confirmadas com identificadores estáveis.
- Decisões DP-001 a DP-012 e DP-014 incorporadas; DP-013 aplicada ao cadastro
  manual, com escolha do provedor ainda sujeita a validação técnica.
- Critérios de aceite e fluxo coerentes com sigilo, prazos, duplicatas,
  avaliação, encerramento e histórico.
- Propostas técnicas não confundidas com integração existente.
- Estado do repositório descrito com base nos arquivos atuais, sem presumir
  código, cadastro ou banco de dados implementados.
- Lacunas restantes identificadas sem inventar comportamento.

## 12. Próximas atividades

A avaliação técnica de provedores de catálogo pode avançar para subsidiar a
escolha técnica em DP-013. Implementação de busca deve preservar a interface
independente do provedor. Critérios de identidade do álbum, acesso de quem sai
do grupo e precedência de múltiplas rodadas sobre uma nota pessoal precisam ser
esclarecidos antes dos componentes que dependem dessas escolhas. Os critérios
de produto para avisos de alteração de prazo estão definidos; implementação e
configuração dos canais precisam ser verificadas.

## 13. Revisão dos cenários

Análise documental baseada nas regras abaixo; não representa teste executado da
aplicação.

| # | Cenário | Comportamento esperado | Regra(s) | Ambiguidade remanescente |
|---|---|---|---|---|
| 1 | Todos indicam normalmente | Ao confirmar a última indicação, cada álbum aparece uma vez; todos os autores continuam ocultos até o encerramento. | RN-001 a RN-004, RN-010 | Nenhuma para esse fluxo. |
| 2 | Participante não indica no prazo | A rodada aguarda a pessoa; ela pode completar a indicação após o vencimento. Álbuns não são revelados e a rodada não encerra apenas pelo prazo; a lista continua fixa. | RN-002, RN-010 a RN-012 | Nenhuma para a progressão. |
| 3 | Duas pessoas indicam o mesmo álbum | Uma única entrada; cada participante avalia uma vez; UI/API não denunciam duplicação antes da revelação; autores são revelados no encerramento. | RN-002 a RN-004, RN-007 | Como determinar que registros representam o mesmo álbum, inclusive edições distintas/cadastro manual. |
| 4 | Duas indicações concluem simultaneamente | Ambas contam como concluídas; só se tornam visíveis quando todas as indicações previstas estão confirmadas. Consolidação segue regra de álbum repetido. | RN-001, RN-002, RN-010 | Nenhuma regra de produto adicional; consistência atômica é implementação. |
| 5 | Alterar indicação após revelação | Envio confirmado antes da revelação não pode ser alterado segundo DP-009; a regra não autoriza edição depois do envio. | RN-019 | Nenhuma. |
| 6 | Autor avalia o próprio indicado | Pode confirmar escuta e avaliar; sua nota entra na média/ranking. | RN-005 a RN-007, RN-013, RN-014 | Nenhuma. |
| 7 | Nota zero | Aceita como nota válida; não equivale a ausência. | RN-006, RN-007 | Nenhuma. |
| 8 | Participante não avalia um álbum | A nota está ausente, não é zero; a rodada continua aguardando e o participante pode terminar a avaliação após o prazo. A contagem inclui somente notas efetivamente dadas. | RN-007, RN-012 | Nenhuma para a progressão normal. |
| 9 | Dois álbuns têm a mesma média | Valores iguais usados na ordenação permanecem empatados; média mostrada com duas casas e número de notas. Não arredondar antes da ordenação; médias diferentes que exibam as mesmas duas casas ainda são ordenadas pelos valores exatos. | RN-007 | Nenhuma para cálculo e ordenação. |
| 10 | Pessoa entra/sai do grupo durante rodada | Entrada após início não a inclui na lista fixa; saída não remove automaticamente a pessoa da lista nem altera contagens. | RN-010 | Permissões de acesso e participação efetiva de quem saiu do grupo durante a rodada. |
| 11 | Consulta de dados ocultos pela API | API não envia escolhas antes da revelação, nem autoria, notas/críticas alheias ou ranking antes do encerramento; não revela duplicatas. | RN-002 a RN-005, RN-014, implicações da seção 8 | Nenhuma ambiguidade de produto sobre ocultação; formato/código HTTP é técnico. |
| 12 | Encerrar com avaliações pendentes | A rodada não encerra enquanto faltar avaliação de qualquer participante para qualquer álbum; o encerramento só ocorre após todas as avaliações. Prazo não substitui conclusão. | RN-012, RN-014 | Nenhuma; o encerramento fica aguardando a avaliação pendente. |
| 13 | Alterar nota após encerramento | A nota/crítica daquela rodada não pode ser alterada; resultado histórico permanece. Uma nota futura publicada por outra rodada pode atualizar a nota pessoal, não o snapshot histórico. | RN-018, RN-019 | Precedência quando contribuições pendentes de mais de uma rodada do mesmo usuário/álbum encerram em ordens diferentes. |
| 14 | Servidor indisponível durante mudança de prazo | Quando a alteração é registrada, o prazo novo passa a valer. A página mostra prazo anterior, novo prazo e horário da alteração. O sistema tenta avisar por e-mail e Discord configurados independentemente; falha de envio não desfaz a alteração e é registrada para o organizador. | RN-011, RN-012 | Regra de produto definida. Se a indisponibilidade impedir confirmar se a alteração foi registrada, a implementação deve recuperar o valor salvo; não se presume que os canais estejam integrados. |

**Decisões incorporadas:** DP-001 a DP-012 e DP-014; DP-013 quanto ao cadastro
manual. A escolha do provedor ainda está pendente de validação técnica. As
regras RN-001 a RN-009 foram preservadas; novas regras RN-010 a RN-019
registram decisões adicionais. Nenhuma funcionalidade é declarada implementada.
