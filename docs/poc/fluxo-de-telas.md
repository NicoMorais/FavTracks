# Fluxo de telas da POC-02

**Status:** esboço documental revisado. As regras de negócio aprovadas em
`regras-de-negocio.md` são a fonte para o comportamento. Este documento não
descreve telas implementadas nem resolve decisões de produto que continuam
pendentes.

## 1. Telas necessárias

1. **Entrar / identificar-se:** permite ao usuário acessar a plataforma.
   Método de autenticação e recuperação de acesso estão pendentes.
2. **Grupos:** lista os grupos de que o usuário é membro, convites disponíveis
   (se houver) e permite abrir um grupo. Criação, convite e entrada dependem
   de regras de acesso ainda não especificadas.
3. **Grupo:** apresenta informações do grupo e suas rodadas. Ações de
   organização só aparecem se a API confirmar que o usuário pode executá-las;
   permissões administrativas ainda estão pendentes.
4. **Criar rodada (organizador):** formulário para tema, participantes e
   prazos de indicações e avaliações. Participantes e ambos os prazos são
   definidos na criação. As regras de autorização para criar/publicar estão
   pendentes.
5. **Rodada — indicação:** permite ao participante pesquisar álbuns por API,
   escolher um resultado ou cadastrar manualmente título e artista quando a
   busca não encontra o álbum, revisar e confirmar sua única indicação.
6. **Rodada — álbuns revelados:** após todas as indicações previstas serem
   concluídas, mostra cada álbum uma vez, sem autoria. É a entrada para a
   avaliação.
7. **Rodada — avaliação:** apresenta os álbuns revelados e permite marcar
   “Ouvi o álbum”, registrar nota de 0 a 5 em incrementos de 0,5 e crítica
   opcional. A própria avaliação pode ser consultada e editada até o
   encerramento.
8. **Rodada — resultado:** após o encerramento, apresenta ranking, médias,
   quantidade de notas, autores das indicações e avaliações/críticas assinadas.
   A consulta não exige ser participante da rodada.
9. **Avisos de prazo (organizador):** a tela da rodada apresenta as alterações
   de prazo já registradas e o resultado/falha dos envios para canais
   configurados. A forma de configurar e-mail/Discord no grupo permanece
   pendente; não se presume integração existente.

As telas 5 a 8 podem ser estados da mesma tela de rodada, em vez de páginas
separadas. Essa composição visual é uma decisão de interface pendente.

## 2. Navegação principal

### Caminho de quem organiza

1. Entrar na plataforma e abrir **Grupos**.
2. Abrir o grupo desejado. A tela do grupo oferece retorno a **Grupos** e
   acesso às rodadas ativas e encerradas que a API permita consultar.
3. Selecionar **Criar rodada** (se autorizado), informar tema, participantes,
   prazo de indicações e prazo de avaliações e confirmar a criação.
4. Abrir a rodada. Durante indicações, consultar tema, participantes previstos
   e prazos, sem visualizar escolhas individuais.
5. Se necessário, antecipar ou prorrogar um prazo. A rodada mostra prazo
   anterior, novo prazo e horário da alteração. O sistema tenta avisar por cada
   canal configurado de forma independente; falha não desfaz a mudança e fica
   registrada para o organizador.
6. Acompanhar o estado da rodada sem acesso privilegiado a indicações alheias,
   avaliações, críticas ou ranking enquanto estiverem ocultos.
7. Após o encerramento efetivo, abrir **Resultado** para consultar os
   resultados publicados. Voltar ao grupo ou a **Grupos** permite selecionar
   outra rodada ou sair da sessão.

### Caminho de quem participa

1. Entrar na plataforma, abrir **Grupos** e selecionar um grupo ou verificar
   um convite recebido. A forma de obter/aceitar convite está pendente.
2. Após entrada autorizada, abrir o grupo; escolher uma rodada ativa ou
   encerrada visível. A tela informa etapa e prazos; a lista de participantes
   fica fixa após o início das indicações.
3. Na etapa de indicação, pesquisar um álbum ou usar o cadastro manual se a
   busca não o encontrar. Revisar e confirmar a indicação. O participante pode
   alterá-la antes de confirmar o envio; depois de enviada, não é editável.
4. Enquanto faltarem indicações previstas, a tela informa que a rodada aguarda
   conclusão, mas não revela álbuns, autoria nem sinais de repetição. O
   vencimento do prazo não libera conteúdo. Quando todas forem concluídas,
   abrir a lista de álbuns consolidados e anônimos.
5. Para cada álbum revelado, marcar “Ouvi o álbum” antes de enviar nota e
   crítica opcional. Consultar ou editar somente as próprias avaliações até o
   encerramento. Não mostrar avaliações alheias nem ranking nessa etapa.
6. Se houver avaliações pendentes, informar que a rodada aguarda; o vencimento
   não encerra a rodada. Quando todos avaliarem todos os álbuns, abrir
   **Resultado**.
7. Consultar o resultado encerrado com notas e críticas assinadas, autores das
   indicações, médias e contagem de notas. Voltar ao grupo permite consultar
   outra rodada; voltar a **Grupos** troca de grupo. Resultados históricos
   permanecem iguais mesmo que notas pessoais sejam atualizadas depois.

### Entradas e saídas entre telas

| Tela | Como entrar | Como sair/continuar |
|---|---|---|
| Entrar / identificar-se | Abrir a aplicação sem sessão válida. | Autenticação concluída leva a **Grupos**; cancelamento/recuperação dependem do método de acesso, ainda pendente. |
| Grupos / convite | Após entrar, ou ao abrir um convite recebido (formato pendente). | Abrir grupo; verificar e aceitar convite se autorizado; sair da sessão. Convite inválido/recusado mantém o usuário em **Grupos** com mensagem. |
| Grupo | Selecionar grupo em **Grupos** ou completar entrada por convite. | Abrir criar rodada, rodada ativa ou rodada encerrada; voltar a **Grupos**. |
| Criar rodada | Ação autorizada na tela **Grupo**. | Cancelar retorna ao grupo sem criar; sucesso abre a rodada criada; erro mantém o formulário preenchido. |
| Rodada — indicação/aguardando | Abrir uma rodada ativa no grupo; após criar, o organizador também chega aqui. | Enviar indicação leva ao estado aguardando; se ainda pendente, abrir formulário; quando todas concluírem, a mesma tela mostra álbuns revelados. Voltar ao grupo não altera a rodada. |
| Rodada — avaliação | Etapa liberada após todas as indicações; pode ser aberta pelo grupo ou continuar na mesma tela. | Salvar/editar permanece na avaliação; conclusão de todas as avaliações abre resultado; voltar ao grupo não altera dados. |
| Resultado/histórico | Abrir rodada encerrada no grupo ou seguir a transição de encerramento. | Voltar ao grupo ou a **Grupos**; não há edição de resultado encerrado. |

As transições condicionadas dependem do estado confirmado pela API. Não há
ação de organizador que force revelação ou encerramento, pois prazo isolado
não os provoca (RN-002, RN-012).

## 3. Conteúdo por etapa e dados solicitados à API

As solicitações abaixo descrevem apenas os dados necessários à tela. A API
deve aplicar autorização e sigilo no servidor e não enviar dados ocultos para
serem apenas escondidos na interface.

| Tela/etapa | Conteúdo visível | Dados solicitados à API |
|---|---|---|
| Grupos | Grupos acessíveis ao usuário e informação básica de cada grupo. | Identificador e nome do grupo e relação do usuário com o grupo. Não solicitar ou exibir dados de grupos sem acesso. |
| Grupo | Nome e informações básicas; rodadas e seu estado geral. Ações de organização dependem de autorização. | Dados do grupo, rodadas visíveis ao usuário e capacidades/autorização para ações. A semântica de associação e permissões permanece pendente. |
| Criar rodada | Tema, participantes escolhidos e prazos separados de indicação e avaliação. Exibir e inserir prazos no horário de Brasília. | Dados necessários para validar participantes e criar a rodada; resultado de criação com identificador, estado e prazos registrados. API não deve retornar indicações ou avaliações inexistentes/ocultas. |
| Indicação, antes da confirmação | Tema, prazo de indicações, situação da própria indicação e busca/cadastro de álbum. Não mostrar opções nem progresso que denuncie repetição ou autoria alheia. | Estado da rodada, prazo, estado da própria indicação, resultados de busca de catálogo e validação/cadastro do álbum. Não solicitar indicações de outras pessoas nem totais que revelem duplicatas. A escolha do provedor de catálogo está pendente de validação técnica. |
| Indicações aguardando conclusão | Mensagem de que a etapa ainda aguarda; prazo de indicação. Não expor álbuns, autores, quantidade de escolhas ou sinais de repetição. | Estado agregado suficiente para determinar que a etapa não foi liberada e prazo. Não receber conteúdo de indicações alheias nem contagens que permitam inferi-lo. |
| Álbuns revelados / avaliação | Após todas as indicações, álbuns consolidados uma vez, sem autores. Mostrar prazo de avaliação e estado da própria confirmação de escuta e avaliação. | Lista consolidada de álbuns sem autoria; prazo e estado da rodada; dados da própria avaliação e confirmação de escuta. Não solicitar avaliações, críticas, autores ou ranking de terceiros antes do encerramento. |
| Avaliação em andamento | Para cada álbum, confirmação manual “Ouvi o álbum”, nota válida e crítica opcional; permitir ver/editar os próprios valores até encerrar. | Álbuns revelados e apenas a avaliação do usuário atual. Envio/atualização de confirmação, nota e crítica; resposta de sucesso e estado atualizado. Não solicitar avaliações alheias ou ranking. |
| Alteração de prazo | Para organizador autorizado: prazo anterior, novo prazo, horário da alteração e estado dos avisos por canal. | Estado atual e histórico de alterações de prazo, confirmação da nova alteração e tentativas/resultado de envio por canal configurado. A API não deve tratar falha de aviso como falha da alteração. Detalhes técnicos de configuração permanecem pendentes. |
| Resultado após encerramento | Autores das indicações, notas e críticas assinadas, ranking por média aritmética não arredondada, média exibida com duas casas e quantidade de notas. | Resultados finais da rodada, autores, avaliações/críticas assinadas, média e contagem. Dados históricos do episódio devem permanecer imutáveis; médias gerais pessoais são informação distinta do resultado da rodada. |

Antes da revelação, a API não retorna álbuns, autoria ou sinais que denunciem
indicações repetidas. Entre revelação e encerramento, retorna os álbuns
consolidados e anônimos e, para o usuário atual, sua própria avaliação; não
retorna avaliações alheias, autoria, críticas alheias ou ranking. Após o
encerramento, retorna os resultados assinados conforme as regras de negócio.

## 4. Estados básicos

Aplicam-se às telas que carregam dados ou enviam alterações:

- **Carregando:** indicar que os dados estão sendo obtidos ou enviados e evitar
  apresentar como vazio um conteúdo ainda não carregado. Em envio de indicação,
  avaliação ou alteração de prazo, sinalizar que a operação está em andamento.
- **Vazio:** explicar o que não existe ou ainda não está disponível e qual
  próximo passo é válido. Exemplos: nenhum grupo acessível; nenhuma rodada no
  grupo; busca sem resultados, com opção de cadastro manual; resultados ainda
  não liberados porque faltam indicações ou avaliações.
- **Erro:** informar que não foi possível carregar ou concluir a operação e
  oferecer nova tentativa quando apropriado. Não declarar uma alteração de
  prazo concluída se não houver confirmação; se a alteração estiver registrada
  e apenas o aviso falhar, manter a alteração e apresentar a falha ao
  organizador. Mensagens de erro não devem incluir dados protegidos.
- **Sucesso:** confirmar a ação e refletir o estado retornado pela API. Após
  confirmação da indicação, não oferecer edição; avaliações continuam
  editáveis até o encerramento.

## 5. Celular e computador

- Usar a mesma hierarquia e os mesmos dados nos dois formatos, com layout
  responsivo.
- Em celular, apresentar conteúdo em coluna, ações principais acessíveis sem
  depender de hover e informações de prazo/etapa próximas à ação relacionada.
- Em computador, aproveitar a largura para listas e detalhes lado a lado quando
  isso não misturar dados com níveis de sigilo diferentes.
- Não usar diferenças de layout para revelar informação que a regra de negócio
  mantém oculta. A API deve aplicar o mesmo controle de acesso em todos os
  clientes.
- Detalhes de navegação móvel (abas, menu ou navegação inferior), breakpoint,
  acessibilidade visual e tratamento de formulários longos são decisões de
  interface pendentes.

## 6. Decisões de interface ainda pendentes

- Método de autenticação e recuperação de acesso.
- Como criar/entrar em grupos, convidar membros e quais permissões permitem
  criar ou publicar rodadas.
- Como selecionar participantes e representar convites ou pessoas sem acesso
  ao grupo.
- Como configurar e-mail e Discord para o grupo e quais estados técnicos de
  envio ficam disponíveis ao organizador.
- Se estados da rodada serão páginas distintas ou uma única tela contextual.
- Navegação específica para celular, breakpoints e acessibilidade detalhada.

Enquanto essas decisões não forem tomadas, o protótipo deve manter os pontos
marcados como pendentes e não inventar regras de acesso ou comportamento.

## 7. Esboços das telas essenciais

Esboços de baixa fidelidade para orientar a conversa de interface; não são
regras adicionais. `[ ]` representa campo/controle, `→` uma ação e textos entre
parênteses são mensagens de estado. Em celular, os mesmos elementos ficam em
coluna e as ações principais permanecem visíveis; em computador, listas e
detalhes podem ocupar colunas separadas sem alterar o sigilo.

### 7.1 Grupos e entrada por convite

```text
┌ Grupos ───────────────────────────────┐
│ Meus grupos                           │
│ [Nome do grupo]             [Abrir →] │
│ [Outro grupo]               [Abrir →] │
│                                        │
│ Entrar em um grupo                     │
│ [Código ou link de convite________]    │
│ [Verificar convite]                    │
│ (Carregando convite… / convite inválido│
│  ou expirado / grupo indisponível)     │
│ [Entrar no grupo]                      │
└────────────────────────────────────────┘
```

- **Mostra:** grupos do usuário; ao verificar convite, somente os dados
  necessários para identificar o grupo e permitir decisão de entrada.
- **Ações:** abrir grupo, verificar convite e aceitar entrada, se permitido.
  Não presume criação de convite, formato, expiração ou política de adesão.
- **Estados:** carregando grupos; vazio (“Você ainda não participa de grupos”);
  erro ao carregar/verificar; sucesso após entrada e navegação ao grupo.
- **Pendente:** se convite é link ou código, como é emitido, se expira, se
  exige aprovação e quais pessoas podem entrar. Esses elementos não foram
  definidos nas regras de negócio; a tela é um esboço sujeito a essa decisão.

### 7.2 Criação da rodada (organizador)

```text
┌ Criar rodada · [Nome do grupo] ───────┐
│ Tema                                  │
│ [__________________________________] │
│ Participantes previstos              │
│ [Selecionar membros________________] │
│ Prazo para indicações (Brasília)      │
│ [Data ______] [Hora ______]           │
│ Prazo para avaliações (Brasília)      │
│ [Data ______] [Hora ______]           │
│ [Cancelar]               [Criar rodada]│
│ (Carregando… / não foi possível criar)│
└────────────────────────────────────────┘
```

- **Mostra/solicita:** tema, participantes previstos e os dois prazos
  apresentados no horário de Brasília. Não sugere participantes por contagem
  ou identidade se a API não confirmar que o organizador pode consultá-los.
- **Ações:** selecionar participantes, inserir prazos e criar. Após sucesso,
  navegar para a tela da rodada na etapa de indicações.
- **Estados:** validação de campos; envio em andamento; erro preservando os
  valores inseridos; sucesso com resumo dos prazos registrados.
- **Pendente:** quem pode criar/publicar, quem pode ser selecionado, e como
  distinguir membro de participante convidado. A lista fica fixa após início
  das indicações (RN-010); a interface não deve oferecer edição depois desse
  ponto.

### 7.2.1 Acompanhamento e alteração de prazo (organizador)

```text
┌ Rodada · Acompanhamento ───────────────┐
│ Etapa: [indicações / avaliações]      │
│ Prazo atual: [data/hora · Brasília]    │
│ [Antecipar/prorrogar prazo…]           │
│ Novo prazo [data ______] [hora _____]  │
│ [Cancelar]                [Salvar]     │
│ Histórico: [anterior] → [novo]         │
│ Alterado em [data/hora]                │
│ E-mail: [estado retornado pela API]    │
│ Discord: [estado retornado pela API]   │
│ (Alteração salva; aviso falhou em …)   │
└────────────────────────────────────────┘
```

- A ação só aparece se a API confirmar autorização. O formulário solicita o
  novo prazo no horário de Brasília; após salvar, mostra prazo anterior, novo e
  horário da alteração (RN-011).
- A confirmação da alteração é independente do resultado dos avisos: falha em
  um canal não desfaz a mudança e fica registrada para o organizador. A
  interface não inventa estados de entrega que a API não fornecer.
- **Pendente:** onde canais são configurados, quais detalhes aparecem e como
  representar tentativas/erros recuperáveis. Integrações não são presumidas
  implementadas.

### 7.3 Envio da indicação (participante)

```text
┌ Rodada · Indicações ──────────────────┐
│ [Tema]             Prazo: [data/hora] │
│ Sua indicação: ainda não enviada      │
│ Buscar álbum                          │
│ [Título, artista ou álbum___________] │
│ [Buscar]                              │
│ Resultados:                           │
│ [Álbum — artista]             [Usar]  │
│ (Sem resultados. Cadastre manualmente)│
│ [Título________] [Artista___________] │
│ [Revisar indicação]                   │
│ Confirme: [álbum escolhido]           │
│ [Voltar]                 [Confirmar]  │
│ (Sua indicação foi enviada)           │
└────────────────────────────────────────┘
```

- **Mostra:** tema, prazo, estado da própria indicação e resultados da busca.
  A revisão contém somente o álbum que o participante está prestes a enviar.
- **Ações:** buscar, selecionar resultado, cadastrar manualmente título e
  artista se a busca não encontrar, revisar e confirmar. Antes da confirmação,
  pode trocar a escolha; depois, a indicação enviada não é editável (RN-019).
- **Estados:** busca carregando; nenhum resultado com alternativa manual; erro
  de busca/cadastro/envio com nova tentativa; confirmação de sucesso.
- **Sigilo:** não mostrar quem já indicou, álbuns selecionados por outras
  pessoas, progresso individual, contagem que denuncie duplicatas ou aviso de
  que outra pessoa escolheu o mesmo álbum (RN-002, RN-007).

### 7.4 Rodada aguardando indicações

```text
┌ Rodada · Indicações ──────────────────┐
│ [Tema]             Prazo: [data/hora] │
│ Aguardando indicações                 │
│ Sua indicação: enviada / pendente     │
│ A rodada ainda não avançou.           │
│ Os álbuns serão apresentados quando   │
│ todos concluírem suas indicações.     │
│                                       │
│ (Prazo vencido; a rodada continua     │
│  aguardando. O prazo não revela       │
│  indicações nem encerra a etapa.)     │
│ [Voltar ao grupo]                     │
└────────────────────────────────────────┘
```

- **Mostra:** tema, prazo e, para o próprio usuário, se sua indicação está
  enviada. Não mostra quantidade de pendências, identidade de quem falta ou
  conteúdo indicado.
- **Ações:** voltar ao grupo; se a indicação própria ainda não foi enviada,
  abrir o formulário de envio. Não permite ao organizador contornar a espera.
- **Estados:** carregando estado da rodada; aguardando; prazo vencido sem
  avanço; erro de atualização sem revelar informações protegidas.
- **Transição:** quando todas as indicações previstas forem concluídas, a mesma
  tela de rodada muda para a etapa de álbuns revelados (RN-002, RN-012).

### 7.5 Álbuns revelados e avaliações (mesma tela em etapas)

**Após todas as indicações, antes de encerrar:**

```text
┌ Rodada · Avaliações ──────────────────┐
│ [Tema]             Prazo: [data/hora] │
│ Álbuns (sem autores)                  │
│ ┌ [Álbum] — [artista] ─────────────┐  │
│ │ [ ] Ouvi o álbum                 │  │
│ │ Nota: [0 ★ ───── 5 ★, passo 0,5] │  │
│ │ Crítica (opcional): [___________] │  │
│ │ [Salvar avaliação]                │  │
│ │ Sua avaliação: [editar]           │  │
│ └───────────────────────────────────┘  │
│ (Aguardando avaliações para encerrar) │
└────────────────────────────────────────┘
```

- **Mostra:** álbuns consolidados uma vez, sem autores; prazo de avaliação e
  estado da própria confirmação/avaliação. A nota e crítica de terceiros e o
  ranking não aparecem.
- **Ações:** marcar “Ouvi o álbum” antes de avaliar; salvar nota válida (0–5,
  incrementos de 0,5) e crítica opcional; consultar/editar a própria nota e
  crítica até o encerramento.
- **Estados:** álbuns carregando; lista vazia apenas enquanto a etapa não foi
  liberada, com explicação de que se aguarda indicações (nunca “nenhum álbum”
  sem contexto); avaliação ainda não iniciada, salva ou atualizada; erro de
  envio; aguardando outras avaliações. Prazo vencido não encerra a rodada.
- **Transição:** quando todos tiverem avaliado todos os álbuns, a mesma tela
  muda para resultado. Não mostrar barra/contagem de progresso que permita
  inferir avaliações alheias antes do encerramento.

### 7.6 Resultado e histórico

```text
┌ Resultado · [Tema da rodada] ─────────┐
│ Encerrada                             │
│ Ranking                               │
│ 1. [Álbum] — média [x,xx] ([n] notas) │
│    Indicado por: [autor(es)]          │
│    [Pessoa]: [nota] · [crítica]       │
│ 2. [Álbum] — média [x,xx] ([n] notas) │
│    ...                                │
│ Histórico da rodada (imutável)        │
│ [Voltar ao grupo]                     │
└────────────────────────────────────────┘
```

- **Mostra:** depois do encerramento, ranking pela média aritmética não
  arredondada, média exibida com duas casas, quantidade de notas, autores de
  todas as indicações consolidadas e notas/críticas assinadas. Resultados
  históricos da rodada não mudam (RN-004, RN-007, RN-015, RN-018).
- **Ações:** consultar resultado; não há ação de editar resultado encerrado.
  A tela pode ser aberta por qualquer usuário da plataforma conforme RN-015.
- **Estados:** resultado carregando; erro com nova tentativa; resultado sem
  avaliações válidas deve refletir os dados existentes sem inventar nota ou
  ranking para ausência; resultado carregado.
- **Sigilo:** essa tela só recebe autores, notas e críticas depois que o
  encerramento foi confirmado pela API. Se ainda não encerrada, permanece na
  tela/estado de avaliação sem revelar campos do resultado.

## 8. Verificação dos percursos

### Participante no celular

O percurso é navegável em coluna: **Entrar → Grupos → verificar/aceitar convite
(se necessário) → Grupo → Rodada/Indicação → Rodada/Aguardando →
Rodada/Avaliações → Resultado → Grupo/Grupos**. O formulário de indicação e
cada cartão de avaliação podem ser empilhados, com botões de ação próximos aos
campos. A própria avaliação é acessível sem tabela larga. O sigilo é igual ao
computador porque os dados ocultos não são enviados pela API.

Esse percurso está coberto como fluxo visual, mas não pode ser considerado
completamente especificado até definir como convites funcionam e como a pessoa
obtém acesso ao grupo. Também falta decidir detalhes móveis de navegação e
acessibilidade; não bloqueiam a sequência conceitual, mas precisam ser
resolvidos antes de fechar o desenho.

### Organizador no computador ou celular

O organizador percorre **Entrar → Grupos → Grupo → Criar rodada → Rodada/
Aguardando indicações → Rodada/Avaliações (acompanhamento sem dados privados)
→ Resultado → Grupo/Grupos**. Em computador, formulário de criação e resumo
podem ficar lado a lado; em celular, ficam empilhados. Em ambos, tema, lista de
participantes e dois prazos precisam continuar claros; o acompanhamento não dá
acesso a indicações, avaliações ou ranking ocultos. Alterações de prazo mostram
histórico e estado de envio dos canais configurados, sem desfazer a mudança
quando um aviso falha.

O percurso do organizador depende de decisão de autorização (quem pode criar,
publicar e alterar prazo) e da política de escolha dos participantes. A tela
pode representar as ações, mas não deve habilitá-las sem confirmação da API.

### Conferência dos critérios documentais desta revisão

Não há no repositório um texto independente com os critérios formais da issue
POC-02; a conferência abaixo usa o escopo solicitado para esta revisão e as
regras RN-001 a RN-019:

- Telas essenciais, conteúdo, ações, mensagens e entradas/saídas estão
  esboçados; as telas da rodada mudam com as etapas.
- O percurso visual de participante e organizador está encadeado para celular
  e computador; telas adaptam o layout sem mudar dados ou sigilo.
- Antes da revelação, não se exibem indicações alheias, duplicatas ou autoria;
  após revelação, os álbuns são consolidados e anônimos e só a avaliação própria
  é visível; após encerramento, resultados assinados são acessíveis conforme
  RN-004, RN-005, RN-007 e RN-015.
- Estados de carregamento, vazio, erro e sucesso são descritos, inclusive o
  caso de falha de aviso sem desfazer uma alteração de prazo.
- Convites, permissões, seleção de participantes e configuração/integração de
  avisos continuam pendências explícitas, não regras presumidas.

Isso conclui a revisão documental do fluxo, mas não basta para declarar
concluída qualquer issue que exija decisões de produto. Em particular, o
percurso de convite depende de definir como convites são emitidos e aceitos, e
os percursos de organização dependem de definir quem pode criar/publicar
rodadas e alterar prazos. Essas decisões precisam ser encaminhadas às issues
responsáveis antes de considerar tais capacidades especificadas.

## 9. Dúvidas reais de interface ainda pendentes

- Convite: link, código ou ambos? Como é gerado, expira ou é revogado? A entrada
  é imediata ou depende de aprovação? Essas respostas determinam os campos e
  estados da tela de grupos.
- Grupo e rodada: quem pode criar/publicar rodadas e alterar prazos? A regra de
  negócio descreve o organizador, mas não define suas permissões.
- Participantes: são selecionados apenas entre membros atuais? Como indicar
  convite pendente ou pessoa que ainda não pertence ao grupo? A lista fica
  fixa após o início das indicações, mas o processo anterior não foi definido.
- Alterações de prazo: como o organizador acessa essa ação e configura os
  canais? As integrações de e-mail/Discord ainda não são presumidas como
  implementadas; a interface só pode mostrar estados que a API realmente
  fornecer.
- Navegação: estados da rodada são uma única página com mudança contextual,
  subpáginas ou abas? O fluxo acima adota uma única tela conceitual para manter
  o contexto, sem decidir a composição final.
- Uso móvel: qual padrão de navegação e breakpoint será usado? Como garantir
  acessibilidade dos controles de nota em escala de meio ponto e de formulários
  extensos?
- Busca/cadastro manual: como distinguir falha temporária da API de busca sem
  resultados? O cadastro manual é permitido quando não encontra; não deve ser
  apresentado como fallback automático para indisponibilidade sem decisão.
