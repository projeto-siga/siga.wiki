## Descreve as versões do siga.

## Introdução

Esta página lista as principais características das versões do SIGA.

Para obter as versões já compiladas clique [aqui](https://drive.google.com/folderview?id=0B_WTuFAmL6ZEempvcjlWUjlHRU0)

Esta página está divida nas seguintes seções:

* [Versões futuras](https://github.com/projeto-siga/siga/wiki/Vers%C3%B5esSIGA/#vers%C3%B5es-futuras)
* [Versões em testes](https://github.com/projeto-siga/siga/wiki/Vers%C3%B5esSIGA/#vers%C3%B5es-em-testes)
* [Versões de produção](https://github.com/projeto-siga/siga/wiki/Vers%C3%B5esSIGA#vers%C3%B5es-de-produ%C3%A7%C3%A3o)


***
***
***

> ## Versões futuras

### Releases futuros (versão 5.0.0) (sem previsão de lançamento) ##
   
 * Sem lançamentos

***
***
***

> ## Versões em testes 

### Homologação (jboss6) (5.0.0-alfa) (previsão para produção: sem previsão)

  * SIGA-GC: (não-visual)  Melhor integração com Siga-SR, preservando a o link entre conhecimentos e itens/ações mesmo quando os nomes são alterados;
  * SIGA-WF: (não-visual)  Aceita a designação sem restrições de hierarquia;
  * SIGA-WF: (não-visual)  Conversão para VRaptor;
  * SIGA-WF: (não-visual) Verificação de permissão de designação de tarefa.
  * SIGA-WF: (não-visual) Permite download do process definition.
  * SIGA-DOC: Nova “origem” para tratar documentos capturados pelo protocolo centralizado
  * SIGA-SR:
    * Ajustes na busca de solicitações, para evitar lentidão nas listagens muito extensas
    * Exibição do cargo e da lotação do solcitante ao abrir ou exibir solicitação
    * Exibição das solicitações relacionadas à direita ao cadastrar solicitação
    * Exibição de pendências e anexos de todo o contexto à direita
    * Definição de prazos, contados considerando apenas horas úteis de trabalho e com estouro notificado à Central na página inicial. 
    * Seleção de um motivo ao fechar solicitação
    * Possibilidade de reclassificar uma solicitação ao fechar
    * Melhorias na integração com a base de conhecimento
    * Liberação do recurso das listas de prioridade
    * Seleção de conhecimento ao fechar a solicitação
    * Status alternativo para a solicitação principal caso as filhas não tenham sido fechadas com o motivo "Atendimento Concluído"
    * Itens menores
      * Abertura da página de cadastro já com campos preenchidos
      * Inclusão do tipo de pendência "Atendimento Agendado"
      * Uso da sigla da solicitação na URL em vez do identificador interno
      * Ajustes diversos
      * Configuração para exibir o número (temporário) da solicitação logo no início do cadastro

  #### OBSERVAÇÕES DE IMPLANTAÇÃO:
  - Os órgãos que possuem cópia do banco de produção da SJRJ deve executar o seguinte script antes de migrar para a versão 5 do SIGA:
    ```delete from corporativo.cp_configuracao where ID_TP_CONFIGURACAO is null;```

  - Os órgãos que usam o siga e desenvolveram modelos JSP devem substituir as tags ww (dependentes do webwork) ou transformar em modelos freemarker. (A tag selecao substitui a ww:selecao das versões anteriores)

  - Inclusão de properties no standalone.xml: **ATENÇÃO: trocar {colocar-ip-maquina-apache:porta} na primeira linha**
```
  <property name="gcservice.endpoint" value="http://{colocar-ip-maquina-apache:porta}/sigagc/servicos/GcService?wsdl"/>
  <property name="gcservice.qname" value="http://impl.service.gc.siga.jfrj.gov.br/"/>
  <property name="gcservice.servicename" value="GcService"/>
```
 
- Necessário atualizar o banco de dados 
 * [SIGA_UTF8_V29_0__Description.sql](https://github.com/projeto-siga/siga/blob/vraptor/siga-ex/src/main/resources/db/migration/SIGA_UTF8_V29_0__Description.sql)
 * [SIGA_UTF8_V30_0__Description.sql](https://github.com/projeto-siga/siga/blob/vraptor/siga-ex/src/main/resources/db/migration/SIGA_UTF8_V30_0__Description.sql)

- Atualizar os arquivos siga-ext.jar e siga-ext-buscat-textual.jar (caso use a extensão da busca textual) [Por causa do problema descrito na issue #321]

- Foi alterada a versão do CKEditor. Caso usuários específicos não estejam conseguindo colar textos no editor, provavelmente é por estarem ainda acessando a versão antiga. Seguir o procedimento descrito em https://github.com/projeto-siga/siga/wiki/Resolvendo-problemas-pontuais-de-colagem-de-textos-no-CKEditor. 

#### CASO EXISTA AMBIENTE CANÁRIO:

 - as configurações do standalone.xml devem apontar apenas para ao ambiente canário (outras configurações também)


***
***
***

> ## Versões de produção

### Versão 4.2.4.10 (jboss6) (06/10/2015)
  * SIGA-DOC:  Atendimento do chamado TRF2-SR-2015/12988.01 (situação funcional 12)

### Versão 4.2.4.9 (jboss6) (01/10/2015)
  * SIGA-DOC:  Corrige erro de Charset

### Versão 4.2.4.8 (jboss6) (29/09/2015)
  * SIGA-DOC: Atendimento ao chamado JFRJ-SR-2015/19033

### Versão 4.2.4.7 (jboss6) (21/09/2015)
  * SIGA-DOC: Corrige erro de marcadores

### Versão 4.2.4.6 (jboss6) (18/09/2015)
  * SIGA-SR: desabilitando listas de prioridade na versão Play

### Versão 4.2.4.5 (jboss6) (21/08/2015)
  * SIGA-DOC:  Alteração do endereço da SGP no modelo. Chamado TRF2-SR-2015/09897.01


### Versão 4.2.4.4 (jboss6) (13/08/2015)
  * SIGA-WF: Corrige erro Array Out of bounds ao transferir tarefas

### Versão 4.2.4.3 (jboss6) (08/07/2015)
  * SIGA-CP-SINC: Corrige finalizacao fazendo shutdown do cache e nao utiliza cache persistente em disco

### Versão 4.2.4.2 (jboss6) (08/07/2015)
  * SIGA-SR: Corrige acordo que estava sendo automaticamente copiado para as solicitações filhas

### Versão 4.2.4.1 (jboss6) (30/06/2015)
  * SIGA-DOC: Corrige NPE no formulário de Contratos: Atesto de Serviços com Frequência.

### Versão 4.2.4.0 (jboss6) (25/06/2015)
  * SIGA-SR: Corrige erro ao atribuir solicitacao para atendente especifico.

### Versão 4.2.3.9 (jboss6) (23/06/2015)
  * SIGA-SR: Substitui Em Andamento por Ativo e  deixa pendente ao criar sol filha

### Versão 4.2.3.8 (jboss6) (23/06/2015)
  * SIGA-DOC: Alteração no modelo de Relação de Parentesco.

### Versão 4.2.3.7 (jboss6) (18/06/2015)
  * SIGA-SR: criada restrição para "Reabrir" uma solicitação, caso a lotação atendente esteja extinta.
  * SIGA-DOC: SIGA-DOC: Usa a data atual do servidor em vez da data da movimentacão durante a assinatura (JFRJ-SR-2015/10834 e outros). 

### Versão 4.2.3.6 (jboss6) (12/06/2015)
  * SIGA-SR: permite escolher local independente do orgao

### Versão 4.2.3.5 (jboss6) (09/06/2015)
  * SIGA-SR: apenas Central deve escalonar via solicitacao filha por default (configuravel)

### Versão 4.2.3.4 (jboss6) (09/06/2015)
  * SIGA-DOC: Correção de modelo

### Versão 4.2.3.3 (jboss6) (02/06/2015)
  * SIGA: Correção da caixa de pesquisa

### Versão 4.2.3.2 (jboss6) (29/05/2015)
  * SIGA-DOC: verificação de movimentacões canceladas ao tratar transferência com retorno.

### Versão 4.2.3.1 (jboss6) (28/05/2015)
  * Inclusão de commits faltantes

### Versão 4.2.3 (jboss6) (26/05/2015)
  * SIGA-DOC: Correção da funcionalidade da transferência de documentos com data de retorno. Quando um documento com prazo para devolução é juntado a outro documento antes de ser devolvido, o sistema atualiza as marcas no documento juntado, eliminando as marcas que indicam pendências de devolução.
  * SIGA-DOC: Correção funcionalidade de transferência de documentos com data de retorno;
  * SIGA: Corrige exibição do número da versão na página inicial;
  * SIGA-PP: Correção na inclusão de peritos.


### Versão 4.2.2.4 (jboss6) (15/05/2015)
  * SIGA-DOC: Corrige problema de alteracao orgao ao editar o documento

### Versão 4.2.2.3 (jboss6) (14/05/2015)
  * SIGA: Altera a verificação do cookie na conversação com o picketlink

### Versão 4.2.2.2 (jboss6) (13/05/2015)
  * SIGA: Ajusta passagem do parâmetro matricula na caixa de pesquisa de documentos

### Versão 4.2.2.1 (jboss6) (13/05/2015)
  * SIGA: Liberação no picket link das urls de busca

### Versão 4.2.2 (jboss6) (12/05/2015)
  * SIGA: Correção da página de monitoramento (testes.action) do siga
  * SIGA-DOC: Correção da caixa de pesquisa de documentos
  * SIGA-WF: Correção das designações em raias
  * SIGA-WF: Correção da url de upload de processos
  * SIGA-WF: Ajuste na designação em procedimentos com raias

### Versão 4.2.1.2 (jboss6) (04/05/2015)
  * SIGA-SR: Pequenas correções
  * SIGA-WF: Correção de Nullpointer Exception

### Versão 4.2.1.1 (jboss6) (04/05/2015)
  * SIGA-SR: Pequenas correções

### Versão 4.2.1 (jboss6) (28/04/2015)
  * SIGA-Sr: 
    * menus para seleção das colunas e detalhes a serem exibidos na listagem de solicitações
    * adição de coluna à tela de listagem para informar o prazo para atendimento
    * salvamento da configuração da tela de listagem feita pelo usuário (ordenação e exibição/ocultação de colunas)
    * envio de notificação por e-mail à equipe atendente quando aberta ou escalonada solicitação destinada àquela equipe, desde que configurada a equipe para recebimento de notificação
    * inclusão, na lista dos possíveis atendentes dentro de uma lotação, das pessoas que não fazem parte da lotação mas que possuem permissão de substituição
    * associação de prioridade (alta, média, planejada...) a solicitações por lista de prioridade, sendo cada prioridade representada por uma cor na tela de listagem e de exibição das solicitações da lista
    * inclusão de recurso para mover uma solicitação para uma determinada posição numa lista de prioridade
    * reativação do recurso de inclusão automática de solicitações em listas de prioridade conforme o item, ação, equipe atendente, etc
    * possibilidade de alterar a prioridade da solicitação em cada etapa do atendimento
    * alteração nas opções disponíveis no campo Gravidade e ocultação dos campos Tendência e Urgência
    * exibição da coluna Atendente no histórico de movimentações independente de estar marcada a caixa Mais Detalhes
    * reestruturações não visuais nos recursos de listas de prioridade e de busca de solicitações
    * correção de erros em listas de prioridade e em outras funcionalidades

* Siga-wf: Permite que todos os usuários do setor executem a tarefa (JFRJ-SR-2015/03620 e JFRJ-SR-2014/00193)

### Versão 4.2.0 (jboss6) (14/04/2015)

 * SIGA: Recuperação de commits perdidos
 * SIGA-DOC: solicitação de agendamento de matérias para o DJE permitirá a tentativa de agendamento para o dia seguinte (D+1).

### Versão 4.1.0 (jboss6) (31/03/2015)

 * SIGA-DOC: solicitação de publicação ao DJE consulta próxima data de publicação automaticamente ao sistema do TRF

Inclusão de properties:
```
#---- webservice com data da próxima data disponível
siga.ex.prod.dje.servidor.dataDisponivel=
```

  * SIGA-DOC: correção do cadastro de tipos de despacho

  * Siga-Sr: 
    * possibilidade de buscar solicitações por lista de prioridade
    * inclusão do tipo de escalonamento "Dados insuficientes" e do tipo de pendência "aguardando resposta do usuário"
    * correção na busca de solicitações filhas por sigla.
    * restrição por órgão de associação de atributo a item e/ou ação, assim como ocorria com a designação.
    * exibição do histórico de classificações de uma solicitação no quadro à direita
    * melhorias no layout da tela de listagem de solicitações
    * substituição dos campos GUT pelo campo Prioridade, na tela de listagem de solicitações
    * inclusão do recurso do calendário no campo Data de Criação, na tela de listagem de solicitações
    * alteração da busca de solicitações por descrição para consultar também as movimentações
    * correção no funcionamento do campo Interlocutor
    * outras melhorias e correções de caráter técnico e/ou em telas de administração

### Versão 4.0.3.1 (jboss6) (18/03/2015)
 * SIGA-SR: correção na busca de solicitações

### Versão 4.0.3 (jboss6) (17/03/2015)
 * SIGA: estabilização geral da versão

### Versão 4.0.0 (jboss6) (27/02/2015)
 * SIGA: lançamento da versão para uso no JBoss6

***
***
***

### Versão 3.15.0.17 (jboss5) (03/03/2015)
 * SIGA-SR: ajustes 

### Versão 3.15.0.16 (27/02/2015)
 * SIGA-SR: ajustes 

### Versão 3.15.0.15 (27/02/2015)
 * SIGA-SR: ajustes 

### Versão 3.15.0.14 (26/02/2015)
 * SIGA: Ajuste no script do modelo inicial 

### Versão 3.15.0.13 (23/02/2015)
 * SIGA-SR: ajustes

### Versão 3.15.0.12 (20/02/2015)
 * SIGA-DOC: Inclusão do botão voltar na tela de erro (CJF-SR-2014/00245)

### Versão 3.15.0.11 (20/02/2015)
 * SIGA-WF: Acerta relatório detalhado

### Versão 3.15.0.9 (10/02/2015)
 * SIGA-SR: 
    * As designações passam a ser gravadas na solicitação e na movimentação; Passa a guardar também a pessoa e lotação que o cadastrante estava substituindo nessas tabelas (não-visual). 
    * Acertando a ordenação do pessoaPosteriores para os projetos play. As ações passam a poder se repetir caso tenham atendentes diferentes, no momento da criação de uma solicitação ou no escalonamento.

### Versão 3.15.0.8 (09/02/2015)

 * CORPORATIVO: Inclusão de índice UNIQUE para CP_SERVICO.SIGLA_SERVICO

### Versão 3.15.0.7 (22/01/2015)

 * SIGA-SR: pequenas correções
### Versão 3.15.0.6 (16/01/2015)

 * SIGA-SR: pequenas correções

### Versão 3.15.0.5 (06/01/2015)

 * SIGA-SR: pequenas correções: alterada forma de acompanhamento para notificar pelo menos a abertura da solicitação para o solicitante. Criada configuração para restringir o acesso ao menu "Conhecimentos". E resolvendo o problema do botão Pesquisar, na popup de busca de item, que não filtrava por solicitação.

### Versão 3.15.0.4 (24/12/2014)

  * SIGA-SR: pequenas correções

### Versão 3.15.0.3 (23/12/2014)

  * SIGA-SR: pequenas correções

### Versão 3.15.0.2 (22/12/2014)

  * SIGA-SR: pequenas correções

### Versão 3.15.0.1 (19/12/2014)

  * SIGA-SR: pequenas correções

### Versão 3.15.0 (17/12/2014)

  * SIGA-DOC: Alteração para arquivamento automático de documentos pessoais pertencentes a servidores que saíram da instituição. 
  * SIGA-DOC: Alteração do nome do link Assinar Digitalmente para Assinar. 
  * SIGA-DOC: Alteração do nome do link Conferir Cópia para Autenticar. 
  * SIGA-DOC: Possibilidade de autenticar um documento ou movimentação que foi assinado com senha. 
  * SIGA:    (não-visual) Possibilidade de configurar mais de um servidor de e-mail. 

Configure o siga.properties no modo antigo (ainda funciona):

```
servidor.smtp=nome_servidor_email
```
ou configure no modo novo:
```
servidor.smtp.0=nome_servidor_email_0
servidor.smtp.1=nome_servidor_email_1
```

  * SiGA-SR:
    * Recurso para definição de acordos de nível de serviço / operacional e seus respectivos requisitos e abrangências (prioridade, equipe atendente, solicitante, etc)
    * Acréscimo de filtro na tela de listagem para busca de solicitações em descumprimento dos acordos configurados
    * Inserção de uma área nas telas de atendimento e cadastramento para exibir o tempo decorrido de atendimento e o prazo
    * Criação da contagem da página inicial "Fora do Prazo", referente a solicitações que já passaram do prazo previsto de atendimento
    * Possibilidade de se escolher escalonar uma solicitação por meio de movimentação ou por solicitação filha
    * Opção de fechar automaticamente a solicitação principal logo que todas as suas filhas sejam fechadas
    * Recursos de juntada, desentranhamento e vinculação de solicitações
    * Criação de tela para gerenciamento de conhecimentos independentemente de estarem ou não os itens e ações designados para uso
    * Diversas alterações estruturais e de interface

### Versão 3.14.0 (02/12/2014)

   * SIGA-DOC: Adequações no sistema para possibilitar que o documento possa ser assinado com login e senha sem necessidade de token

   * Siga-Sr:
     * Possibilidade de definir um perfil como abrangência de uma designação em adição aos escopos já disponíveis, como lotação e órgão
     * Envio de notificação para o atendente de uma solicitação quando uma das suas solicitações filhas é fechada
     * Inserção de campo na tela de criação de solicitação filha para definição manual do atendente, substituindo opcionalmente o atendente pré-designado
     * Opção de visualizar as movimentações das solicitações filhas ao se exibir o histórico de movimentações da solicitação principal
     * Criação do estado A Fechar, para indicar solicitações em andamento cujas filhas foram todas fechadas
     * Alterações estruturais e de interface

   * Siga-Gc:
     * Recurso para inserir imagens na própria tela de criação/edição do conhecimento, sem necessidade do clique no OK e da troca de tela
     * Possibilidade de restringir visualização e edição de conhecimento a um perfil, além de a lotação e pessoa

### Versão 3.13.0.3 (28/11/2014)
   * SIGA-DOC: Retorno da releitura da página ao alterar o destinatário
   * SIGA-SR: pequenas correções

### Versão 3.13.0.2 (24/11/2014)

   * SIGA-SR - pequenas correções

### Versão 3.13.0.1 (21/11/2014)

   * SIGA-SR - Correção de importação de XML

### Versão 3.13.0 (18/11/2014)

   * SIGA-GI -  Melhora das mensagens ao cadastrar novo usuário (JFRJ-SR-2014/00207)

   * SIGA-DOC -  Alteração para retirar vinculação ao documento pai na duplicação do documento (CJF-SR-2014/00222)
   * SIGA-SR - Novas funcionalidades
      * Aplicação de ferramenta para ordenação e filtragem (jQuery dataTables) em diversas telas de listagem
      * Definição de vários itens/ações por designação
      * Recursos para gravação de solicitação como rascunho, com código temporário e sem todos os campos obrigatórios preenchidos
      * Campo para se informar que o contato entre o cadastrante e o solicitante foi feito por um determinado interlocutor
      * Campos para se informar a data e a hora e o meio (telefone, e-mail...) do contato inicial entre o interloturor/solicitante e o cadastrante
      * Definição de tipo para os atributos
      * Exibição da descrições dos atributos no cadastro de solicitação
      * Possibilidade de se cadastrar várias pendências simultâneas por solicitação, exibidas numa lista de pendências à direita
      * Reorganização da página de cadastro de solicitação
      * Inclusão dos Campos em texto livre Abrangência, Justificativa, Priorização de listas de prioridade
      * Interface para configuração de permissões por tipo na tela de edição de listas de prioridade
      * Retirada automática de listas de prioridade ao ser fechada ou cancelada uma solicitação
      * Inclusão do botão + na listagem de solicitações, para exibição de modo ampliado, sem corte no teor e no último andamento
      * Exibição da prioridade da solicitação (de planejado a imediato) conforme os valores de gravidade, urgência e tendência informados no cadastro de solicitação
      * Busca de itens de configuração por similaridade (exemplo: siga-ex, siga-doc), no cadastro de solicitação
      * Associação de peso a pessoas/lotações no cadastro de item de configuração, a ser usado no cálculo da prioridade de uma solicitação
      * Associação de gestores a um item de configuração
      * Substituição do texto Criar Solicitação Filha por Escalonar
      * Possibilidade de o atendente de uma solicitação filha criar uma "irmã"
      * Permissão para o atendente da solicitação pai dar andamento nas solicitações filhas
      * Estruturação da aplicação para as seguintes funcionalidades, que serão liberadas em breve:
         * Exibição, num quadro à direita, do tempo decorrido no cadastramento/atendimento de uma solicitação
         * Exibição resumida, num quadro à direita, das solicitações relacionadas à atual, com possibilidade de se filtrar ou listar de modo detalhado
         * Juntada de solicitações
         * Vinculação de solicitações
         * Inclusão automática de solicitações em listas de prioridade
         * Redefinição do prazo de atendimento de uma solicitação
         * Cadastro de horário de atendimento de equipes

### Versão 3.12.0.2 (11/11/2014)

  * HOTFIX: Reversão das alterações para transferência e arquivamento automáticos. 

### Versão 3.12.0.1 (07/11/2014)

  * HOTFIX: Alteração para excluir marcas no arquivamento automático exceto a marca de Arquivo Corrente.

### Versão 3.12.0 (04/11/2014)
  * SIGA-DOC: Formulários em Freemarker podem buscar informações através de webservices
  * SIGA: alterações no cache de configurações para atualizar apenas configurações recentes
  * SIGA-DOC: Alterações para contemplar transferência e arquivamento automáticos em documentos inacessíveis. 
  * SIGA-CP: Inclusão de grants para SIGA e SIGA-WF no CP_COMPLEXO
  * SIGA-DOC: Possibilidade de assinar despachos (curtos) em lote - demanda priorizada Comitê Gestor 

### Versão 3.11.1.1 (23/10/2014)

  * HOTFIX: Cosignatários não conseguiam acessar o link de assunatura do documento.

### Versão 3.11.1 (21/10/2014)

  * Alteração de properties
```
siga.wf.mail.link.tarefa = http://siga/sigawf/task.action?tiId=
siga.wf.mail.link.documento = http://siga/sigaex/expediente/doc/exibir.action?sigla=
```
  * SIGA-GC: retirada condição do botão gravar, que antes verificava se existia alguma alteração no texto. Essa condição não contemplava os selects que definem a visualização, edição do conhecimento e nem o tipo de conhecimento.

  * SIGA: Exibição do número de versão na página inicial do siga

  * SIGA-DOC: (refactoring) cria método isEletronicoEPossuiPeloMenosUmaAssinaturaDigital() e aprimora isAssinadoEletronicoPorTodosOsSignatario()

  * SIGA-DOC: Não permite criar processo com anexos na parte geral (quando um documento era convertido em processo antes de ser finalizado e este documento tinha anexos na parte geral). 

  * SIGA-GI:  Alteração para incluir permissão de perfil de gerir grupos delegados para permitir que o usário possa gerenciar grupos de distribuição. (JFRJ-SR-2014/00154)

### Versão 3.11.0 (07/10/2014)

  * Siga: Acerto na formatação da tela de troca de senha para o Internet Explorer 9.
  * Siga: [Acessibilidade] O menu principal do Siga passa a ser acessível pelo teclado.
  * Siga-Doc: Mostrando nome da pessoa ao apontar o mouse p/ a informação da matricula que acompanha o estado do documento, no topo da tela de exibição.
  * Siga-Doc: Em atendimento ao chamado CJF-SR-2014/00223, vinculação feita a documento localizado em outra lotação passa a ser exibida também no gráfico daquele documento.
  * Siga-Doc: Em atendimento ao chamado JFRJ-SR-2014/00185, documentos filhos arquivados ou cancelados passam a não aparecer na lista de pendências.
  * Siga-Sr: Correção na busca de solicitações por item de configuração e ação, que não trazia entre os resultados solicitações cujo item ou ação tivesse sofrido alteração desde o cadastro dessas solicitações.
  * Siga-Gc: Possibilidade de se informar um endereço de e-mail para o sistema dar ciência do conhecimento. Além disso, a já existente notificação a pessoa ou lotação também passa a enviar e-mail.
  * Siga-Sr/Siga-Gc: Quadro de conhecimentos relacionados, à direita da tela de cadastro de solicitação, passa a exibir apenas os conhecimentos relacionados ao item e à ação escolhida e os atrelados a um item ou ação de nível superior ao escolhido.
  * Siga-Sr/Siga-GC: Quadro de conhecimentos relacionados, à direita da tela de cadastro de solicitação, passa a mostrar apenas o título do conhecimento, não mais uma parte do texto.  
  * Siga-Sr/Siga-Gc: Abertura do módulo de gestão de conhecimento a partir do cadastro de solicitação passa a se dar em janela separada
  * Siga-GC: Incluídos os tipos de conhecimento "Erro Conhecido" e "Procedimento", que carregam templates predefinidos.
  * Siga-Sr: Tamanho dos arquivos anexos limitado a 2MB.
  * Siga-Sr: Passa a ser possível, a um usuário com permissão de uso sobre uma lista de prioridade, incluir qualquer chamado na lista, mesmo que o chamado não esteja consigo.
  * Siga-Doc: O SIGA permitia que uma pessoa pudesse DESSOBRESTAR um documento mesmo que ela não estivesse com o mesmo desde que ela fosse ATENDENTE do documento. Foi observado que o problema ocorria também com as movimentações VINCULAR, CANCELAR DOCUMENTO e REDEFINIR NIVEL DE ACESSO.
  * Siga-Doc: Alteração para não aparecer link Assinar Digitalmente em documento totalmente assinado (pelo subscritor e cossignatários).

### Versão 3.10.1.1 (26/09/2014)
  * Siga: correção no cálculo das marcas da transferência com data de retorno para os casos de transferência feita com despacho.

### Versão 3.10.1 (23/09/2014)

   * SIGA-WF: início automático de workflow no modelo de solicitação de horas extras
   * Siga-Doc: formulário Inscrição para fins do Edital de Redistribuição de Cargos para os órgãos SJRJ, SJES e TRF2.
   * Siga-Doc: ajuste do fluxo do link visualizar informações completas. Ao voltar para página de exibição antiga, o link apontava diretamente para a página que continha possíveis movimentações canceladas. Agora, o link aponta para a página exata da versão anterior.
   * Siga-DOC - Método criado em funçõesEL para ser utilizado pelo Freemaker (alteração interna)

### Versão 3.10.0.4 (19/09/2014)
  * Siga: sessão definida para 30 minutos

### Versão 3.10.0.3 (16/09/2014)

  * Siga-Doc: Alteração para o link Refazer permanecer ativo enquanto o documento não estiver totalmente assinado.

  * Siga-Doc: Correção de erro na busca da lotação de publicação ao agendar publicação no DJE

### Versão 3.10.0.2 (15/09/2014)


  * Siga-Doc: correção de Nullpointer ao montar o código resumido do documento
  * Siga-Doc: compatibilização do método aExibir com a versão antiga.

### Versão 3.10.0.1 (11/09/2014)


  * Siga-Doc: ajustando largura da tabela de movimentações, pois em alguns casos o conteúdo vazava para cima do quadro lateral direito; liberando a opção Exibir Informações Completas em documentos temporários para se ter acesso à operação de exclusão de cossignatário (enquanto não existe um quadro na direita que liste e possibilite excluir os cossignatários)

### Versão 3.10.0 (09/09/2014)

  * Siga-GC: Alterada forma de anexação de arquivos: possibilidade de inserir mais de um arquivo de uma vez(no máximo 6 arquivos).
  * Siga-SR: Ajustado o recurso de gerar itens na base de conhecimento a partir da tela de cadastro de solicitação.
  * Siga-Doc: coluna DT_FECHAMMENTO renomeada para DT_FINALIZACAO (alteração não visível pelos usuários)
  * Siga-Doc: Exibição simplificada de documentos *passa a ser o modo _default_ de exibição, substituindo a tela atual de exibição*. As instruções sobre o funcionamento da nova tela encontram-se neste link: https://docs.google.com/document/d/1WYZxRppYOLmbA2tTDxc8slx3Kh_rt-Jm254f0tbyqsg/edit?usp=sharing.


### Versão 3.9.2 (02/09/2014)

* Siga-Doc: Ajuste nas marcas do documento transferido com data de retorno programada para o mesmo dia. Se a transferência de retorno não for realizada até o final do dia, só começa a mostrar que a devolução está fora do prazo no dia seguinte, através da adição das marcas "A devolver (Fora do prazo)" e "Aguardando devolução (Fora do prazo)" ao documento.
* Siga-Doc: WebService  que permite outros sistemas criarem documentos no siga-doc.

### Versão 3.9.1 (26/08/2014)

* Siga-Doc: Mudanças na página de exibição simplificada de documentos. Por enquanto, para acessar essa página, é necessário substituir a palavra _exibir_, na URL, por _exibirNovo_, respeitando o N maiúsculo; ex.: _http://sigat.jfrj.jus.br/sigaex/expediente/doc/exibirNovo.action?sigla=JFRJ-MEM-2014%2F00248_):   
* Exibição gráfica da tramitação do documento (visto que não são mais exibidas as transferências no histórico)
* Exibição gráfica dos documentos relacionados (vinculados, filhos, apensos, etc); deixam de ser exibidas a lista de documentos filhos e a de apensos
* Lista com todos os volumes/vias do documento e as marcas de cada um(a)
* Lista com as pendências do documento (anexos e despachos não assinados, expedientes filhos não juntados)
* Lista com os perfis vinculados ao documento (gestores, interessados, etc)
* Alteração na posição da informação sobre o cadastrante do documento - passa a ficar junto do De e do Para
* Alteração na posição da informação sobre o nível de acesso - passa a ficar num tópico separado do quadro lateral direito
* Exibição das movimentações do histórico em cores 

* SIGA-DOC: Alteração para listar substiuições futuras. 

* SIGA-DOC: Otimização na funcionalidade Transferência em lote.

### Versão 3.9.0 (19/08/2014)

- SIGA-DOC: Inclusão de nova funcionalidade de transferência com data de retorno programada. Ao realizar transferência, tem-se a possibilidade de informar um data para a devolução do documento. Quando uma lotação transferir um documento com data de retorno, serão adiconadas duas marcas ao documento: "Aguardando devolução" para a lotação que transferiu e "A devolver" para a lotação que vai receber o documento. Caso o documento não seja devolvido na data programada, a marca "Aguardando devolução" irá mudar para "Aguardando devolução (Fora do prazo)" e "A devolver" irá mudar para "A devolver (Fora do prazo)". (Comitê Gestor)
- SIGA-DOC: Mudança na ordem em que a situação dos expedientes e dos procesos é exibida na página inicial do Siga-doc.
- SIGA-DOC: Criação de nova coluna (ORD_MARCADOR) na tabela CP_MARCADOR e inserção de valores para este campo.
- SIGA-DOC: No quadro resumo da tela do documento exibe o número do boletim interno que o documento foi publicado e no caso do boletim interno exibe os documentos que foram publicados.
- SIGA-GI: Inclui configurações para definir quem pode inserir e-mails ou fórmulas nos grupos de distribuição manual (para evitar erros na geração de contatos)
- SIGA-DOC: Define um nível mínimo de enquadramento para o plano de classificação documental
Nível mínimo de enquadramento (opcional) 
 siga.ex.classificacao.nivel.minimo.de.enquadramento = 4
    
### Versão 3.8.1 (12/08/2014)

- SIGA-GC: substituição do editor de texto por um editor html
- SIGA-DOC: Cria descrição do documento automaticamente, quando configurado no modelo

### Versão 3.8.0 (05/08/2014)

- SIGA-WF: Acerta layout da tela de administração do SIGA-WF para IE9
- SIGA-DOC: Inclusão do atributo "lazy=false" nas propriedades ExFormaDocumento
- SIGA-DOC: Tela para consulta e cadastro de Tipo Documental (ExFormaDocumento)
- SIGA-DOC: Método que formata CNPJ
- SIGA-DOC: Corrige problema na tela de cadastro de modelo quando o idMod era null
- SIGA-GI: alteração para que o nome do serviço seja customizado na página de acesso a serviços. Acrescentando script do banco para criação das labels dos serviços sincronizáveis. E desabilitando colunas para novos serviços (alterações estruturais não visíveis para o usuário).
- SIGA-DOC: Alteração no método podeAcessarDocumento() para incluir configuração de acessar qualquer documento.

### Versão 3.7.1 (29/07/2014)

- SIGA-GI: verificação de lotação gestora não informada
- SIGA-DOC: disponibilizada página que exibe informações sobre pessoas ou lotações (Comitê Gestor).
- SIGA-DOC: possibilidade de fazer busca "rápida" (localizada no topo do lado direito) para encontrar uma lotação ou pessoa. Para localizar uma pessoa ou lotação do mesmo órgão do usuário logado, basta digitar a sigla da lotação (Ex.: SESIA) ou a matrícula do magistrado/servidor. Caso a lotação ou pessoa seja de outro órgão é necessário digitar a sigla do órgão junto (Ex: CFSTI, T2STI para usuário logados pela JFRJ).

### Versão 3.7.0.1 (23/07/2014)

- SIGA-DOC: Corrige Método que não estava permitindo finalizar documentos externos pois os documentos externos não tem subscritor.

### Versão 3.7.0 (22/07/2014)

- SIGA-DOC: Possibilitar que pessoas externas à JF assinem anexos (Comitê Gestor)
- Demandas ISSX (alterações estruturais não visíveis para o usuário)
- Correção erro: Cannot append null value
- Correção erro relatório Despachos e Transferências (SIGADOC)

### Versão 3.6.3 (15/07/2014)

- SIGA-DOC: Correção método de acesso de documento para subscritor, cossignatários e perfis vinculados quando o nível de acesso é restrito.
- SIGA-WF: Novo design de mapa de processos e webservices de integração com o SIGA-DOC.

### Versão 3.6.2 (09/07/2014)

- SIGA-DOC: Resolução do problema do nome do cadastrante no resumo do documento.
- SIGA-DOC: Resolução da solicitação TRF2-SR-2014/00066 (Tela de arquivamento corrente em lote exibe a parte Geral do processo, ao invés de exibir os volumes.)

### Versão 3.6.1 (01/07/2014)

- SIGA: Ao despachar, abrir uma nova tela, mantendo a principal aberta. (Comitê Gestor)
- SIGA: Abrir anexo em janela separada por default.  (Comitê Gestor)

### Versão 3.6.0 (20/06/2014)

- Funcionalidades para destinação de documentos (arquivamento permanente, eliminação, etc)
Visto que, a partir desta versão, os arquivamentos de processo passam a se dar no Geral, em vez de no volume, é necessário corrigir os arquivamentos anteriores usando a action **sigaex/expediente/doc/corrigir_arquivamentos_volume**, passando pela URL os parâmetros **de** (ID do documento onde se iniciará a varredura, padrão 1), **ate** (ID de documento para terminar a varredura, padrão  99999999) e **efetivar** (true ou false, ou seja, com ou sem commit, padrão  false) _

### Versão 3.5.1 (13/06/2014)

- SIGA: Limpa status das threads para reduzir erros de conexões do datasource

### Versão 3.5.0 (11/06/2014) ([siga.properties.3.5.0.template](https://docs.google.com/file/d/0B_WTuFAmL6ZEb0JjVnRXMDExeWs))

- Configuração dos datasources para aplicações play.
- Alteração de properties: permitir uso de datasources para aplicações play.
- Alteração de atributo --papel-- para tipo (XML JFRJ)
- Corrige opção de eletrônico Default quando a página é alterada.
- Corrige opção de eletrônico Default no primeiro carregamento da página.

### Versão 3.4.0 (03/06/2014)

- SIGA-CP-SINC: Nova rotina de importação dos terceirizados.
- SIGA-CP-SINC: Criação de view na base de produção
- SIGA-DOC: Correção modelo SGP:Manutenção de vantagens pessoais
- SIGA: No link "Sou um novo usuário", definição imediata da senha no AD.
- SIGA: No link "Sou um novo usuário", correção de exibição mensagem em caso de falha ou sucesso na operação
- SIGA: No link "Sou um novo usuário", exibição de mensagem caso o usuário ainda não possa realizar o procedimento por falta de sincronização entre os sistemas RH/CORPORATIVO/AD.
- SIGA-DOC: Melhoria de performance na exibição da lista de documentos na tela transferência em lote
- SIGA-CP-SINC-LDAP: Inclusão de parâmetro para indicar quem pode ter e-mail criado no AD
- SIGA-CP-SINC-LDAP: Remoção de acentos nos objetos do AD durante o sincronismo
- SIGA-CP-SINC-LDAP: Alteração de properties:
Define quem tera e-mail durante a criacao do usuario no AD.
    siga.cp.sinc.ldap.jfrj.prod.expressao.usuarios.criar.email = pessoa.tipoServidor != null && !pessoa.tipoServidor.equals(4)

### v3.3.9 (29/05/2014) (sem alterações no siga.properties)
  
- SIGA-DOC: Exibe o nome e a lotação do cadastrante na parte de resumo do documento na tela exibe.jsp
- SIGA-DOC: Corrige notifacação de emails quando a movimentação de despacho com transferência for assinada.

### v3.3.8 (27/05/2014) (sem alterações no siga.properties)
  
- SIGA-SR: ajuste menu Serviços (JFRJ-SR-2013/00079)
- SIGA-DOC: Permite ao gestor do documento finalizar
- SIGA-DOC: Corrige nullpointer em esqueci minha senha quando a matrícula e o cpf não são informados.
- SIGA-DOC: Corrige erro na tela de anexação que estava dando mensagem que o documento não pôde ser anexado por causa do volume ter sido encerrado automaticamente.
- SIGA-DOC: Retira exigência de que processo interno importado tem que ter o número do sistema antigo
- SIGA-DOC: Inclui verificação do tipo de movimentação ao enviar e-mail
- SIGA-DOC: Substitui o envio de e-mail pelo Notificador.java ao assinar a movimentação
- SIGA-DOC: Remove do código o endereço do siga-doc que é informado nos email e passa a utilizar a propriedade

### v3.3.7 (21/05/2014) (sem alterações no siga.properties)

- SIGA-DOC: Correção da rotina de geração de RTF

### v3.3.6 (21/05/2014) (sem alterações no siga.properties)

- SIGA-DOC: Correção da rotina de transferência de e-mail ao notificador

### v3.3.5 (20/05/2014) (sem alterações no siga.properties)

- SIGA-DOC: Adaptação da rotina de transferência de e-mail ao notificador
- SIGA-PP: Alteração do nome do menu de "Perícias INSS" para "Perícias Médicas"
- SIGA-TP: Inclusão do datasource do SIGA-TP
  
### v3.3.4 (14/05/2014) ([siga.properties.3.3.4.template](https://docs.google.com/file/d/0B_WTuFAmL6ZETGh5Tk00UlJHVWM))

- SIGA-GI: Corrige lentidão na página de acesso a serviços (self-service)
- SIGA-WF: Correção de nullpointer exception quando uma lotação deixa de existir
- SIGA-DOC: Cria propriedade para o cabeçalho superior esquerdo.
- SIGA-DOC: Cria propriedade para o Título e Subtítulo dos modelos.
- SIGA-DOC: Atualiza a trigger de proteção do siga-doc.

Alterações no siga.properties:
    siga.cabecalho.titulo=Poder Judiciário
    siga.ex.modelos.cabecalho.titulo=PODER JUDICIÁRIO
    siga.ex.modelos.cabecalho.subtitulo=JUSTIÇA FEDERAL

### v3.3.3 (10/05/2014) 
- SIGA-DOC (CORREÇÃO): Corrige o problema que impede a anexação de documentos (não-PDFs, gerado pelo próprio siga) se o documento não está assinado
  
### v3.3.2 (09/05/2014) 
- SIGA-DOC (CORREÇÃO): Corrige o problema de não exibir o link de anexar arquivo se o documento não está assinado.

### v3.3.1 (08/05/2014)
- SIGA: Não considera pessoas que estão sem cargos como servidores. Esse método foi alterado para corrigir o modelo 'SGP: Comunicações de Alterações de Frequência' que estava incluindo terceirizados na lista de servidores.
- SIGA-DOC: Não permite exibir informações completas de documentos temporários
- SIGA-DOC: Não permite criar anexo em documento que está juntado
- SIGA-DOC: Não permite autuar documento que esta arquivado ou sobrestado
- SIGA-DOC: Não permite algumas movimentações quando o documento eletrônico ainda não foi assinado por todos os subscritores.
- SIGA-DOC: Não permite cancelar disponibilização no DJE.
- SIGA-DOC: Documentos para o DJE tem que ter o nível de acesso público.
- SIGA-DOC: Só é possível redefinir nível de acesso de documento publicados no BIE e DJE para servidores que tem permissão de gerenciar publicações no BIE ou DJE.
- SIGA-DOC: Corrige o método para verificar se um documento foi publicado no BIE.

### v3.3.0 (29/04/2014)([siga.properties.3.3.0.template](https://docs.google.com/file/d0B_WTuFAmL6ZEUkVrM3ktYzdpOGc))

Alterações de Funcionalidades
- SIGA-WF: Inclusão de médias de grupos no relatório detalhado
Alterações Técnicas
- Adequação do formato XML ao manual.
- CORRECAO: Remove nullpointer exception dos logs ao acessar via ajp
Alterações no siga.properties:
CARIMBO PROCESSO
    siga.ex.textoSuperiorCarimbo = Justiça Federal

### v3.2.0 (24/04/2014)</h3> ([siga.properties.3.2.0.template](https://docs.google.com/file/d/0B_WTuFAmL6ZEYzFmdmFIYlJwQVk))

Alterações de Funcionalidades
- SIGA-DOC: Envia e-mail para o setor de publicações informando quando um documento foi publicado no boletim interno ou DJE.
Alterações Técnicas
- CORRECAO: Corrige busca de modelo ativo.
- CORREÇÃO: Corrige aspas duplas no conteúdo do documento
Alteração no siga.properties
Configuracao publicacao BIE e DJE
   siga.ex.dje.lista.destinatario.publicacao=email@email.com.br
   siga.ex.bie.lista.destinatario.publicacao=email@email.com.br

### v3.1.1 (10/04/2014) (sem alteração no siga.properties)
### Alterações de Funcionalidades

- Adaptações menores no formulário de capacitação.

### Alterações Técnicas

- CORREÇÃO: Permite função colar (CTRL+V) no Internet Explorer 11
- CORREÇÃO: Alteração para corrigir adaptação da rotina de email de transferência para a nova estrutura da classe ExEmailNotificao

### v3.1.0 (08/04/2014) (sem alteração no siga.properties)
Alterações de Funcionalidades
- Inclusão da Tela de Cadastro de Email de Notificação, podendo incluir email ou email de pessoa ou email de lotação para uma pessoa ou uma lotação.
- Alteração do layout de email de notificação de movimentação do    documento
Alterações Técnicas
- Alterações no banco de dados referentes à tabela Ex_Email_Notificacao:
- Inclusão das colunas id_pessoa, pessoa_email, lotacao_email.
- Retirada da constraint que impede que id_lotacao seja nulo.
- Criação da respectiva sequence.
- Alteração dos dados do campo id_lotacao para os id's iniciais de cada lotação.
Alteração no siga.properties:

### v3.0.8 (01/04/2014) (sem alteração no siga.properties)

- CORREÇÃO: correção do modelo de ofício quando o tipo de autoridade for membro do Tribunal Regional Federal.
- MELHORIA: alterações para possibilitar uso do navegador Internet Explorer 11 futuramente.

### v3.0.7 (27/03/2014) (sem alteração no siga.properties)
- FIX: Correção no mapeamento de DpPessoa
- SIGA-GC: permissão de visualização se o usuário tiver que tomar ciência de um conhecimento.
- SIGAGC: Alteração na funcionalidade "Limpar" (dados) na pesquisa de conhecimentos.

### v3.0.6 (25/03/2014)</h3> (sem alteração no siga.properties)
- FIX: Correção na finalização de documentos físicos do siga-doc

### v3.0.5 (20/03/2014)</h3> (sem alteração no siga.properties)

- SIGA-DOC: Na movimentação de juntada ou vínculo, exibir a descrição do documento, além de seu número.
- SIGA-DOC: "Gestor" tenha permissão para editar, ou seja, apareça para ele o comando "EDITAR" (independentemente de se tratar de TMP ou documento finalizado).
- SIGA-DOC: Movimentação de "SOBRESTAR"  liberada para os documentos PENDENTES DE ASSINATURA.
- SIGA-DOC: Visualizar no quadro inicial o número de documentos no arquivo corrente.

### v3.0.4 (18/03/2014) (sem alteração no siga.properties)
  
- SIGA-DOC: Exibe Arquivo Corrente no quadro inicial.
- SIGA-DOC: Exibe a descrição do documento alvo nas movimentações de juntada e vinculação.
- SIGA-DOC: Não permite cancelar a última via de um documento pois estava gerando erros nas marcas do mobil geral.
- SIGA-DOC: Permite Sobrestar um documento antes de assinar.
- SIGA-DOC: Proteção contra NullPointerException no ExMobil.compare
- SIGA-DOC: Diminuindo delay do salvamento automático para 2 minutos
- SIGA-WF: Acerta exibicao de relatorios do workflow
- SIGA-WF: Inclusao do metodo de download utilizado no deploy do fluxo
- SIGA-WF: Acerta dependencia para relatorios
- SIGA-PP: 2014.0.2
- SIGA-RI: Alterado de url para uri a referência armazenada.
- SIGA-GC: Acertado o pessoaLotaSelecao pois a url absoluta passada para o método proxy era localhost. Acertado também:
- SIGA-SR: Gerar relatorio de solicitacoes por localidade para varios atendentes
- SIGA-SR: Corrigindo detalhes oriundos do ultimo commit do Sigasr
- SIGA-SR: Inclusao classe Corporativo
- SIGA-SR: Pequenas mudancas no codigo referentes aos ultimos commits
- SIGA-SR: Pequeno acerto no TestUtil
- SIGA-SR: Configuracao de permissao sobre lista de prioridade; outras pequenas alteracoes
- SIGA-SR: Acertos nos relatorios - Classes para importar dados do corporativo e importar para xml - Ajustes na rotina
- SIGA-SR: Deixar pendente passa a possibilitar agendamento
- SIGA-SR: Exclusao do tempo de pendencia das solicitacoes - Criacao da marca Agendado - Rotina para exibir pesquisa
- SIGA-SR: Relatorio solicitacoes agendadas
 
### v3.0.3 (07/03/2014) (sem alteração no siga.properties)

- SIGA-DOC: Corrige parametro modulo das caixas de selecoes
- SIGA-DOC: Inclui verificacao de classificacao documental ativa
	 
<h3>v3.0.2 (07/03/2014)</h3> (sem alteração no siga.properties)

- SIGA-GC: retirado o anexar arquivo de dentro do editar temporariamente, pois gera um erro quando o conhecimento aind
	
<h3>v3.0.1 (07/03/2014)</h3> (sem alteração no siga.properties)

- SIGA-DOC: Corrige modulo para caixa de selecao de documentos na tela de juntada
	
<h3>v3.0.0 (06/03/2014)</h3> (sem alteração no siga.properties)
- Versão maven

<h3>v2.11.11 (18/02/2014)</h3> (sem alteração no siga.properties)
- SIGA-DOC: Corrige erro "Erro ao copiar as propriedades do modelo anterior"
- SIGA-DOC: Alteração para corrigir Desobrestamento
- SIGA-CP-SINC: Preparativos para importacoes de tipos de lotacao
- SIGA-DOC: Verifica se um documento já foi publicado em algum boletim interno para evitar que o mesmo documento entre em dois boletins.
- SIGA-DOC: Muda o link Ver/Assinar para somente Ver quando o despacho curto já está assinado.

<h3>v2.11.10 (11/02/2014)</h3> (sem alteração no siga.properties)
- SIGA-DOC: Não permite criar anexo se o volume está sobrestado.
- SIGA-DOC: Não permite encerrar volume se o volume está arquivado.
- SIGA-DOC: Não permite criar anexo em volume que está arquivado.
- SIGA-DOC: Melhora mensagem quando o sistema depois de uma assinatura não consegue fazer a juntada automática.

<h3>v2.11.9 (04/02/2014)</h3> (sem alteração no siga.properties)
- SIGA-DOC: Não permite juntar um documento a um volume sobrestado.
- SIGA-DOC: Não permite Abrir novo volume quando o último volume está sobrestado.
- SIGA-DOC: Não permite encerrar volume quando este está Sobrestado.
- SIGA-DOC: Corrige mensagem de redefinição de nível de acesso de documento.
- SIGA-DOC: Solicita motivo quando o documento pai do cancelamento de juntada for eletrônico.
- SIGA-DOC: Não permite juntar um documento físico a um documento eletrônico.
- SIGA-DOC: Não pode abrir novo volume se o processo não está assinado.
- SIGA-DOC: Não permite encerrar volume quando o processo não está assinado.
- SIGA-DOC: Inclusão de trigger de movimentações.
- SIGA-DOC: Não exibe o link de cancelar movimentação do tipo despacho quando esta movimentação for a última.

<h3>v2.11.8 (07/01/2014)</h3> (sem alteração no siga.properties)
- SIGA-DOC: Correções no formulário de Serviço Extraordinário.

<h3>v2.11.7 (19/12/2013)</h3> (sem alteração no siga.properties)
- SIGA-DOC: Corrige erro na publicação do BIE.

<h3>v2.11.6 (16/12/2013)</h3> (sem alteração no siga.properties)
- SIGA-DOC: Corrige método que remove do dossiê folhas de desentramento que não fazem parte do processo.

<h3>v2.11.5 (05/12/2013)</h3> (sem alteração no siga.properties)
- SIGA-DOC: Cria tela para cadastro de Feriados
- SIGA-DOC: Corrige método que estava deixando apensar volumes que não estavam na mesma lotação.
- SIGA-DOC: Impede desapensação de volume de processo eletrônico quando o volume está apensado ao próximo.

<h3>v2.11.4 (28/11/2013)</h3> (sem alteração no siga.properties)
- SIGA-DOC: Remove tabelas dos documentos RTF que são enviados para o DJE
- SIGA-DOC: Corrige erro na funcionalidade de inclusão automática de Cosignatário

<h3>v2.11.3 (26/11/2013)</h3> (sem alteração no siga.properties)
- SIGA-DOC: Criação automatica de cosignatário quando o modelo possui um atributo cosignatário
- SIGA-DOC: Corrige folha de desentramento que estava aparecendo em processo errado
- SIGASR: Permite anexação de arquivo para solicitações pendentes


<h3>v2.11.2 (21/11/2013)</h3> (sem alteração no siga.properties)
- Tela de cadastro de feriados

<h3>v2.11.1 (13/11/2013)</h3> (sem alteração no siga.properties)
- Tamanho do botão "Visualizar Publicação" do DJE aumentado

<h3>v2.11.0 (12/11/2013)</h3>([siga.properties.template](https://code.google.com/p/projeto-siga/downloads/detail?name=siga.properties.2.11.0))

- Rotina que impede que vários cliques sejam realizadas por impaciência do usuário em esperar a resposta do sistema. Isso é necessário para não sobrecarregar os servidores.
- Melhorias de desempenho na visualização de movimentações e do dossiê.

- Inclusao de propeties do sigawf (limites da média no relatório)
    ###################
    ###   siga.wf   ###
    ###################
    
    siga.wf.rel.estatisticas.gerais.media.truncada.min	=	5
    siga.wf.rel.estatisticas.gerais.media.truncada.max	=	25
    
    #Propriedades referentes à aplicação sigapp
    sigapp.desenv.play.db.user=#usuário
    sigapp.desenv.play.db.pass=#senha
    


<h3>v2.10.20 (24/10/2013)</h3>(Sem alterações no siga.properties)
- Alterado o modo de retorno dos arquivos PDFs

<h3>v2.10.19 (24/10/2013)</h3>(Sem alterações no siga.properties)
- Correção nos links de arquivos para DJE
- Alterado o método de leitura do blob, visando reduzir o uso de heap.

<h3>v2.10.18 (18/10/2013)</h3>(Sem alterações no siga.properties)
- Corrige horário de verão para DJE

<h3>v2.10.17 (17/10/2013)</h3>(Sem alterações no siga.properties)
- Alteração para consultar Orgãos Externos ordenados por nome

<h3>v2.10.16 (16/10/2013)</h3>(Sem alterações no siga.properties)
- Inclui tratamento de PDFs com rotação de 180 graus


<h3>v2.10.15 (15/10/2013)</h3>(Sem alterações no siga.properties)
- Corrige url do visualizar impressão do despacho curto


<h3>v2.10.13 (08/10/2013)</h3>(Sem alterações no siga.properties)
- Interface de cadastro de órgãos externos
- Inclusão de cache de pdfs

<h3>v2.10.12 (04/10/2013)</h3>(Sem alterações no siga.properties)
- Salvamento automático do documento durante a edição.

<h3>v2.10.11 (01/10/2013)</h3>(Sem alterações no siga.properties)
- Melhorias de performance
- Ajustes para exibir cedidos lotados na lotação no self-service

<h3>v2.10.10 (24/09/2013)</h3>(Sem alterações no siga.properties)
- Inclui script bytecode instrumentation do hibernate (a versão de produção está ainda funcionando sem bytecode instrumentation)
- pequenas correções

<h3>v2.10.9 (17/09/2013)</h3>(Sem alterações no siga.properties)
- Melhoria de performance na tela de listagem de documentos.
- Alteração do texto na página de self-service nos serviços FS-*

<h3>v2.10.8 (12/09/2013)</h3>(Sem alterações no siga.properties)
- Opção de alteração da lotação de publicação na tela de agendamento/solicitação de publicação.

- Opção de alteração da descrição do documento para publicação (respeitando a limitação de 256 caracteres) na tela de agendamento/solicitação de publicação.

- Liberação de descrição acima de 256 caracteres no ato da criação do documento.

- Correção de marcações duplicadas de publicação (BI, DJE) quando o usuário copia um documento publicado e cola na tela de criação de outro documento.

- Identificação de problemas no arquivo RTF ou de tamanho do arquivo RTF acima do suportado, avisando o usuário e bloqueando o agendamento de publicação.


<h3>v2.10.7 (10/09/2013)</h3>(Sem alterações no siga.properties)
- Altera query de pesquisa de documentos para utilizar parâmetros.
- Correção no despacho único na transferência em lote
- Correção da exclusão de substituição

<h3>v2.10.6 (03/09/2013)</h3>(Sem alterações no siga.properties)
- Verifica na movimentação de transferência se a lotação de destino possui permissão de receber documento.
- Corrige verificação se uma pessoa pode cadastrar qualquer substituição.
- Não exibe a marca "Sem Efeito" na folha de desentranhamento.
- Permite o cadastrante de uma Anotação excluir essa anotação de qualquer lotação que ele estiver.

<h3>v2.10.5 (30/08/2013)</h3>(Sem alterações no siga.properties)
- Corrige assinatua CAPICOM que não estava retornando para a tela do documento depois da assinatura.

<h3>v2.10.4 (29/08/2013)</h3>(Sem alterações no siga.properties)
- Uma movimentação só é considerada rascunho se o documento for eletrônico.

<h3>v2.10.3 (27/08/2013)</h3>(Sem alterações no siga.properties)
- Permite excluir anexos não assinados.
- Aplica a mesma regra de visualização de documentos "Cancelados" para os documentos "Sem Efeito".

<h3>v2.10.2 (13/08/2013)</h3>(Sem alterações no siga.properties)
 - Corrige bug em permissões atribuídas a perfis

<h3>v2.10.1 (08/08/2013)</h3>(Sem alterações no siga.properties)
 - Corrige envio de e-mails para utilizar sempre o mais atual

<h3>v2.10.0 (06/08/2013)</h3>(Sem alterações no siga.properties)
 - Inclui assinatura em lote utilizando a capicom

<h3>v2.9.2 (05/07/2013)</h3>([siga.properties.template](https://code.google.com/p/projeto-siga/downloads/detail?name=siga.properties.2.9.2))

- Correção na funcionalidade de colocar em vermelho o nome do subscritor que ainda não assinou o documento.

<h3>v2.9.1 (02/07/2013)</h3> 

- Corrige problema no cancelar Transferência Externa quando o documento está apensado.
- Corrige problema que estava deixando autuar e criar anexo quando um documento está transferido para órgão externo.
- Corrige erro que recebia documento transferido para órgão externo quando o usuário fazia uma anotação.
- Inclui tela para solicitar motivo ao tornar um documento sem efeito
- Corrige erro quando se cria documento interno importado sem informar o modelo.
- Corrige título da página de atendimento de pedidos de publicação no DJE.
- Corrige problema de documentos interno importado sem modelo.
- Não permitir Assinar/Conf. cópia em anexos enquanto o mobil está em
transito.
- Só permite juntada de documento eletrônico quando o documento está
assinado por todos os subscritores.
- Ao tornar um documento sem efeito, encerra tarefas do siga-wf associadas



<h3>v2.9.0 (18/06/2013)</h3> 

Alterações no siga.properties:
    siga.sgp.cst.[ambiente].url =       /SigaRHDadosCadastrais

- Inclui menu do módulo de consulta do RH
- Inclui gestor do grupo de distribuição

<h3>v2.8.1 (14/06/2013)</h3> 

- Correção do link nos e-mails de notificação

<h3>v2.8.0 (13/06/2013)</h3> ([siga.properties.template](https://code.google.com/p/projeto-siga/downloads/detail?name=siga.properties.2.8.0))

Alteração no siga.properties (classificação documental)
    # #################################### 
    # ##    Classificação Documental    ## 
    # #################################### 
    
    #mascara classificacao documental
    siga.ex.classificacao.mascara.entrada		=	([0-9]{0,2})\\.?([0-9]{0,2})?\\.?([0-9]{0,2})?\\.?([0-9]{0,2})?([A-Z])?
    siga.ex.classificacao.mascara.saida			= 	%1$02d.%2$02d.%3$02d.%4$02d
    siga.ex.classificacao.mascara.javascript 	= 	99.99.99.99
    
    #/------Nome dos níveis da máscara-----------------	/
    #/	Nome significativo para cada nível da máscara. 	/
    #/	O primeiro (nivel zero) deve sempre ser NULL. 	/
    #/	Impacta na interface do usuário					/
    #/------------------------------------------------	/
    siga.ex.classificacao.mascara.nomeNivel.0	= 	NULL
    siga.ex.classificacao.mascara.nomeNivel.1	= 	Assunto
    siga.ex.classificacao.mascara.nomeNivel.2	= 	Classe
    siga.ex.classificacao.mascara.nomeNivel.3	= 	Subclasse
    siga.ex.classificacao.mascara.nomeNivel.4	= 	Atividade
    
    #---mascara antiga
    #siga.ex.classificacao.mascara.entrada		=	([0-9]{0,2})\\.?([0-9]{3})?\\.?([0-9]{2})?
    #siga.ex.classificacao.mascara.saida		= 	%1$02d.%2$03d.%3$02d
    #siga.ex.classificacao.mascara.javascript 	= 	99.999.99

- Na exibição em html, coloca em vermelho o nome do subscritor que ainda não assinou o documento. Para esta funcionalidade ser executada o texto com o nome do subscritor precisa estar entre os comentários
`<!-- INICIO SUBSCRITOR ${doc.subscritor.id} --> e <!-- FIM SUBSCRITOR ${doc.subscritor.id} -->.`

- Permite excluir substituição através do menu
- Juntada só pode ser desfeita quando a movimentação for a última documento de referência.

<h3>v2.7.0 (06/06/2013)</h3> 

- Correção na tela de Erro.
- Não considera na contagem de páginas de um volume para encerramento automático os anexos da parte geral do processo.

<h3>v2.6.9 (28/05/2013)</h3> 

- Não permite cancelar juntada de documento quando o documento principal for um processo que possui numeração automática. Neste caso será necessário Desentranhar o documento.
- Corrige a certidão de encerramento de volume.

<h3>v2.6.8 (24/05/2013)</h3> 

- Apenas correções

<h3>v2.6.7 (23/05/2013)</h3> 

- Apenas correções

<h3>v2.6.6 (20/05/2013)</h3> ([siga.properties.template](https://code.google.com/p/projeto-siga/downloads/detail?name=siga.properties.2.6.6))

- Encerra volume de processos eletrônico automaticamente quando o volume atinge 200 páginas

Alteração no siga.properties:
    #Data de início de obrigação de assinatura de anexos e despachos em documentos eletrônicos.
    siga.ex.dataInicioObrigacaoDeAssinarAnexoEDespacho = 01/01/2013

<h3>v2.6.5 (15/04/2013)</h3> ([siga.properties.template](https://code.google.com/p/projeto-siga/downloads/detail?name=siga.properties.2.6.5))

- Melhorias na Tela de Cadastrar Possíveis Substitutos
- Adaptação para utilizar os módulos Play com o Apache (instruções [aqui](https://code.google.com/p/projeto-siga/wiki/ExecutarProjetosPlay))
- Eliminação do método aAjaxProxy da Play Action e do xwork, visto não ser mais necessário
- Alterações para não ser mais necessário montar URL's completas
- Eliminação do comando setInstanceFollowRedirects, do ConexaoHttp
- Transferência do código da classe SigaSrPlugin para a classe SigaPlugin, no siga-play-module, copiando agora para Play.configuration as propriedades do siga.properties necessárias ao Play
- Criação da classe SigaApplication para conter trechos reutilizáveis por outras aplicações além do sigasr
- Inclusão do currentTimeMillis nos gadgets do sigasr e do sigagc
- Alterações necessárias no CpConfiguracao e Abstract para criação do método getConfigAtual

Alterações específicas do sigasr:
- Inclusão de chamadas a assertAcesso() nas actions de administração do sigasr
- Ao editar designação ou associação, passa a buscar antes o objeto atual, pra impedir alteração do histórico
- Correção do método criarFilha(), na Application
- Página de associação de tpAtributo passa a listar também inativas. Botão Reativar na pág de edição.
- eliminação dos caches de atendente, pré-atendente e pós, devido a já estar funcionando a limpeza apenas condicional do cache de configuração.
- Integração do SIGAGC com o SIGASR e correção do selecao.tag para
funcionar com o apache no ambiente de desenvolvimento

Alteração no siga.properties:
    # *Substituir* as propriedades incluídas na versão 2.6.4 pelo trecho a seguir:
    
    ###############
    ### Play Framework ###
    ###############
    
    sigasr.desenv.play.db.user=#usuario
    sigasr.desenv.play.db.pass=#senha
    
    sigagc.desenv.play.db.user=#usuario
    sigagc.desenv.play.db.pass=#senha
    
    desenv.play.db.url=#url
    desenv.play.db.driver=#caminho da classe. Ex.: oracle.jdbc.OracleDriver
    desenv.play.jpa.dialect=#caminho da classe. Ex.: org.hibernate.dialect.Oracle9Dialect
    desenv.play.jpa.debugSQL=#true ou false
    
    desenv.play.mail.smtp.host=#host
    desenv.play.mail.smtp.user=#usuario
    desenv.play.mail.smtp.pass=#senha
    desenv.play.mail.debug=#true ou false
    desenv.play.mail.smtp.port=#porta
    desenv.servidor.principal=#servidor. Ex: localhost


<h3>v2.6.4 (05/04/2013)</h3> ([siga.properties.template](https://code.google.com/p/projeto-siga/downloads/detail?name=siga.properties.2.6.4))
- Funcionalidade de Autuar Expedientes
- Melhorias na tela de Gerenciar Substitutos
- Ajustes na classe ModeloPropriedade, com inclusão de método para trazer todas as propriedades cuja chave contenha certo texto
- Inclusão do schema na definição das tabelas por anotação
- Alterações necessárias para inclusão das propriedades url e url.interna, que visa corrigir erros referentes a chamadas a URL's
- Alterações necessárias para extrair do arquivo application.conf configurações que devem estar fora da aplicação (configurações de banco, e-mail e URL's)
- Fim da variável ${serverAndPort} para chamar os links do próprio Siga. SigaSR agora faz esse trabalho pelo método replaceBarraSigas
- Exibição da hierarquia de itens e serviços passa a ser pela coluna Título
- Retirada do label "aa" inserido para teste na página de listagem de designações
- Alterações do siga.properties
  `


  siga.sr.desenv.play.db.url= #endereço do banco
  siga.sr.desenv.play.db.driver= #driver
  siga.sr.desenv.play.db.user= #usuário
  siga.sr.desenv.play.db.pass= #senha
  siga.sr.desenv.play.jpa.debugSQL= #true ou false
  siga.sr.desenv.play.mail.smtp.host= #servidor de e-mail
  siga.sr.desenv.play.mail.smtp.user= #usuário
  siga.sr.desenv.play.mail.smtp.pass= #senha
  siga.sr.desenv.play.mail.debug= #true ou false
  siga.sr.desenv.play.mail.smtp.port= #porta
  
  siga.base.desenv.url= #endereço do Siga para o usuário. Ex.: http://siga/siga
  siga.base.desenv.url.interna= #endereço do Siga para o sistema. Ex.: http://servidor:8080/siga
  
  siga.ex.desenv.url=#endereço do Siga-Doc para o usuário.
  siga.ex.desenv.url.interna=#endereço do Siga-Doc para o sistema.
  
  siga.sr.desenv.url=#endereço do Siga-Serviços para o usuário.
  siga.sr.desenv.url.interna=#endereço do Siga-Serviços para o sistema.
  `



<h3>v2.6.3 (20/03/2013)</h3> ([siga.properties.template](https://code.google.com/p/projeto-siga/downloads/detail?name=siga.properties.2.6.3))
- Inclusão do módulo Siga Serviços, que envolve os projetos sigasr e siga-play-module, oriundos do branch sigasr.
- Alterações necessárias nos projetos já existentes para adequação ao novo módulo. As *principais* dessas mudanças são as seguintes:
- Inclusão da chamada na página inicial, no menu e no campo de busca do cabeçalho, que agora faz request para um Selecao genérico (em vez de chamar diretamente o Siga-Doc). Esse, por sua vez, repassa o texto digitado no campo de busca para o Siga-Doc ou para o Siga Serviços.
- Diversos ajustes nas anotações das classes do Corporativo, usadas pelo Siga Serviços em vez dos arquivos XML.
- Modificação no CpConfiguracao.hbm.xml para, assim como nas anotações, referenciar as novas colunas HIS_DT_INI e HIS_DT_FIM (seguindo o padrão HistoricoSuporte), em vez das agora inutilizadas DT_INI_VIG_CONFIGURACAO e DT_FIM_VIG_CONFIGURACAO.
- Criação da PlayAction, acessada pelo Siga Serviços para obter o usuário logado e as informações do cabeçalho.
- Adição da classe ConexaoHTTP, que facilita chamadas nesse protocolo e está sendo usada para comunicação entre o Siga e o Siga Serviços.
- Renomeação do diretório src, do siga-cp, para app, de modo a poder esse projeto ser definido como módulo do Siga Serviços, o que possibilita o enhancement das classes do Corporativo pelo Play! Framework, impedindo conflitos. Apenas algumas classes continuaram no diretório src.
- Alterações do siga.properties
  Caso se esteja executando o Siga Serviços, deve ser incluída a referência, como no exemplo abaixo:
  `
  siga.sr.desenv.url=http://localhost:9000/sigasr
  siga.sr.prod.url=http://servidor:8080/sigasr
  `
- Inclusão de link para Download da assinatura e do documento original na tela de autenticação de documento por usuário externo.
<h3>v2.6.2 (05/03/2013)</h3>  (Sem alterações no siga.properties )
- altera o nível de log de info para debug

<h3>v2.6.1 (28/02/2013)</h3>  (Sem alterações no siga.properties )
- Correção de bug: Stream Closed

<h3>v2.6 (27/02/2013)</h3> ([siga.properties.template](https://code.google.com/p/projeto-siga/downloads/detail?name=siga.properties.2.6)) <font color="red">alteração</font>

- Tornar documento sem efeito.
- Criação de novos relatórios.
- Inclusão de link para abrir PDF no SIGA-DOC
- Código de barras for afastado para a direita para não cobrir a numeração de página.
- Incluída página de resumo do procedimentos ativos no SIGA-WF
- Pequenas correções

- Novo formato para grupos de segurança automáticos no siga.properties

- Seguintes alterações no siga.properties:

Devem ser removidos
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].prefixo.grupo.seg.auto.secretaria		=	
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].sufixo.grupo.seg.auto.secretaria		=	_sec_gs
    
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].prefixo.grupo.seg.auto.gabinete		=	
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].sufixo.grupo.seg.auto.gabinete		=	_gab_gs
    
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].prefixo.grupo.seg.auto.juiz		=	
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].sufixo.grupo.seg.auto.juiz		=	_juiz_gs
    
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].prefixo.grupo.seg.auto.pub		=	
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].sufixo.grupo.seg.auto.pub		=	_pub_gs
Devem ser inseridos
    #----- Define servicos sincronizaveis --------------------------/ 
    # Formato: svc:NOME-SVC,condensado:[true/false],pfx:[_prefixo],sfx:[_sufixo]
    # svc - sigla do CP_SERVICO sincronizavel que vai para o AD
    # condensado - true/false. [Determina se deve ser criado um único grupo ou um para cada lotação].
    # pfx - prefixo a ser utilizado pelo grupo 
    # sfx - sufixo a ser utilizado pelo grupo
    #---------------------------------------------------------------/
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].servicosSincronizaveis.0		= 	svc:FS-RAIZ,condensado:false,pfx:,sfx:_gs
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].servicosSincronizaveis.1		= 	svc:FS-SEC,condensado:false,pfx:,sfx:_sec_gs
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].servicosSincronizaveis.2		= 	svc:FS-GAB,condensado:false,pfx:,sfx:_gab_gs
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].servicosSincronizaveis.3		= 	svc:FS-JUIZ,condensado:false,pfx:,sfx:_juiz_gs
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].servicosSincronizaveis.4		= 	svc:FS-PUB,condensado:false,pfx:,sfx:_pub_gs
    siga.cp.sinc.ldap.[LOCALIDADE].[AMBIENTE].servicosSincronizaveis.5		= 	svc:GOGLOBAL,condensado:true,pfx:,sfx:_svc_gs

<h3>v2.5.2 (31/01/2013)</h3> (siga.properties sem alterações)
- Correção no processamento dos PDFs
- Pequenas correções

<h3>v2.5.1 (17/01/2013)</h3> (siga.properties sem alterações)
- Corrige erro de cancelar pedido de publicação no DJE
- Melhora o redimensionamento de pdfs estampados
- Altera as Siglas JFRJ e JFES para SJRJ e SJES quando enviar para o DJE.
- Correção no relatório para buscar a lotação correta no caso de existir
lotações com a mesma sigla em órgãos diferentes. 



<h3>v2.5 (21/12/2012)</h3> (siga.properties terá alterações)

- Assinatura com política
- Documentos com mais de 2 letras na sigla do documento (a partir de
2013)
- Configuração de manter a numeração através dos anos

- Alterações do siga.properties
    #-------------------------------------------------------------/
    # Configuracoes Assinatura Digital
    #-------------------------------------------------------------/
      
    # Indica a classe responsável por processar as assinaturas digitais
    siga.cd.assinatura.digital = br.gov.jfrj.siga.cd.ext.CdAssinaturaDigitalExt
      
    siga.cd.ext.politica.crl
    siga.cd.ext.politica.ocsp
    siga.cd.ext.politica.signer
    siga.cd.ext.politica.crl=/home/jboss/sigadoc_resource/policy/repository/crl
    siga.cd.ext.politica.ocsp=/home/jboss/sigadoc_resource/policy/repository/ocsp
    siga.cd.ext.politica.signer=/home/jboss/sigadoc_resource/policy/repository/signer
    siga.cd.ext.politica.folder=/home/jboss/sigadoc_resource/policy/icp-brasil
    siga.cd.ext.politica.oid.2.16.76.1.7.1.1.1=/home/jboss/sigadoc_resource/policy/icp-brasil/v1/cades/PA_AD_RB.der
    siga.cd.ext.politica.oid.2.16.76.1.7.1.2.1=/home/jboss/sigadoc_resource/policy/icp-brasil/v1/cades/PA_AD_RT.der
    siga.cd.ext.politica.oid.2.16.76.1.7.1.3.1=/home/jboss/sigadoc_resource/policy/icp-brasil/v1/cades/PA_AD_RV.der
    siga.cd.ext.politica.oid.2.16.76.1.7.1.4.1=/home/jboss/sigadoc_resource/policy/icp-brasil/v1/cades/PA_AD_RC.der
    siga.cd.ext.politica.oid.2.16.76.1.7.1.5.1=/home/jboss/sigadoc_resource/policy/icp-brasil/v1/cades/PA_AD_RA.der
    siga.cd.ext.politica.oid.2.16.76.1.7.1.1.2.1=/home/jboss/sigadoc_resource/policy/icp-brasil/v2_1/cades/PA_AD_RB_v2_1.der
    siga.cd.ext.politica.oid.2.16.76.1.7.1.2.2.1=/home/jboss/sigadoc_resource/policy/icp-brasil/v2_1/cades/PA_AD_RT_v2_1.der
    siga.cd.ext.politica.oid.2.16.76.1.7.1.3.2.1=/home/jboss/sigadoc_resource/policy/icp-brasil/v2_1/cades/PA_AD_RV_v2_1.der
    siga.cd.ext.politica.oid.2.16.76.1.7.1.4.2.1=/home/jboss/sigadoc_resource/policy/icp-brasil/v2_1/cades/PA_AD_RC_v2_1.der
    siga.cd.ext.politica.oid.2.16.76.1.7.1.5.2.1=/home/jboss/sigadoc_resource/policy/icp-brasil/v2_1/cades/PA_AD_RA_v2_1.der
    siga.cd.ext.act.cert=policy-signature/tsp/Autoridade Certificadora do Tempo de Teste.crt
    siga.cd.ext.act.url=http://localhost:8081/actcs/request
    siga.cd.ext.proxy.endereco=
    siga.cd.ext.proxy.porta=
    siga.cd.ext.proxy.user=
    siga.cd.ext.proxy.senha=
    siga.cd.ext.ORGANIZATION_NAME=Tribunal Regional Federal da 2a Regiao
    siga.cd.ext.ORGANIZATION_LICENSE=
    siga.cd.ext.cadeia.confianca=/home/jboss/sigadoc_resource/trusted
    siga.cd.ext.cache.LCR=/home/jboss/sigadoc_resource/cache-crl
    
    #-----------------------------------------/
    # Configuração de nova sigla de documentos/
    #-----------------------------------------/
    
    siga.ex.anoInicioAcronimoNoCodigoDoDocumento = 2013


- Alterações na macro de extensão de assinatura

    [#assign ext_assinatura_com_politica = false /] 
    [#assign ext_assinatura_config_remoto = true /]
    [#macro extensaoAssinador]    
    
           [#if lote == 'true']
              [#assign emLote = "em Lote" /]  
           [#else]
              [#assign emLote = "(Java)" /]
           [/#if]
    
           [#if botao == 'ambos']
              <input type="button" name="cmdConfCopia" id="cmdConfCopia" onClick="javascript: incluiApplet(true,false)" value="Conferir Cópia ${emLote!""}" class="gt-btn-large gt-btn-left">
              <input type="button" name="cmdAssinar" id="cmdAssinar" onClick="javascript: incluiApplet(false,false)" value="Assinar ${emLote!""}" class="gt-btn-large gt-btn-left">       
           [#else]
              <input type="button" name="cmdAssinar" id="cmdAssinar" onClick="javascript: incluiApplet(false)" value="Assinar ${emLote!""}" class="gt-btn-large gt-btn-left">
           [/#if]
           [#if !ext_assinatura_config_remoto]
            <input type="button" name="cmdConfigurar" id="cmdConfigurar" onClick="javascript: incluiApplet(false,true)" value="Configurar Assinador" class="gt-btn-large gt-btn-left">
           [/#if]
    
    
    
            <div id="applet"></div>
            
            <script type="text/javascript">                
    
    
    		function checkAppletStarted(configurar) {
                      
                      var started = false;
                      if (document.applets['oApplet']) {
    			try {
    				started = document.applets['oApplet'].isStarted();
    			} catch (err) {}
                      }
    		
                      if (!started){
    			window.setTimeout("checkAppletStarted()", 1000);
                      }else{
                        if (configurar) {
    			document.applets['oApplet'].showConfiguration();
                        } else {
                        	document.applets['oApplet'].markAllDocuments();
                        	document.applets['oApplet'].signAndSendMarkedDocuments();
                        }
                      }
    
    		} 
    
    		function incluiApplet(copia,configurar){
    
                      
                      var urlbase= "${request_scheme}://${request_serverName}:${request_localPort}" ;
                      var codebase= urlbase + "/siga-ext-assinatura/applet";
                      var code= "br/com/esec/signapplet/DefaultSignApplet.class";  
                      var nextURL= "${nextURL}";
                      var urlPath= "${urlPath}";
                      var arquivos = "";
                      var action= "${jspServer}";
                      
                      var urlHash;
                      if (${ext_assinatura_com_politica?string('true','false')})
                        urlHash = "/semmarcas/hash/";
                      else
                        urlHash = "/semmarcas/hashSHA1/";
                      
                      if (copia)
                          action= "${jspServer}" + "?copia=" + copia; 
                      
       
                      
                      if (${lote!""} == true) {
                      
                          if($("input[name^='chk']:checked").length == 0){
                               alert('Nenhum arquivo selecionado');
                          }else{    
                                                
                               jQuery("input[name^='chk']:checked").each(function(index) {
                                    arquivos = arquivos + '<param name="Arquivo.'+index+'" value="'+
                                               $('input[name="pdf'+this.name+'"]').val()+'"><param name="url.'+
                                               index+'" value="'+ urlbase + urlPath + urlHash +
                                               $('input[name="url'+this.name+'"]').val()+'"/>'});
    		      }
                       }else{                  
                          arquivos = '<param name="Arquivo.0" value="'+
                                           $('input[name^="pdfchk"]').val()+'"><param name="url.0" value="'+  urlbase + 
                                      urlPath + urlHash + $('input[name^="urlchk"]').val()+'"/>';
                       }  
                      
                      var parametrosPolitica;
                      if (${ext_assinatura_com_politica?string('true','false')}) {
                           parametrosPolitica = 
                             ' <param name="addCertificatePath" value="true"/>'
                             + ' <param name="policyAlias" value="ad-rb" />'
                             + ' <param name="policyAliasField" value="POLICY" />'
                             + ' <param name="certificateField" value="CERTIFICATE" />'
                             + ' <param name="policyListURL" value="${request_scheme}://${request_serverName}:${request_localPort}/siga-ext-assinatura/selecionarPolitica" />'
                             + ' <param name="hashAlgorithmField" value="HASH_ALGORITHM" />'
                             + ' <param name="envelopeType" value="cades" />'
                      } else {
                           parametrosPolitica = 
                               ' <param name="digestAlgorithm" value="SHA1"/>'
                             + ' <param name="signingAlgorithm" value="SHA1withRSA"/>';
                      }
    
                      var parametrosConfig;
                      if (${ext_assinatura_config_remoto?string('true','false')}) {
                           parametrosConfig = 
                               ' <param name="config.type" value="remote"/>'
                             + ' <param name="config.field" value="sdk-web-config.properties"/>'
                             + ' <param name="config.download" value="'+codebase+'/sdk-web-config.properties"/>';
                      } else {
                           parametrosConfig = 
                               ' <param name="config.type" value="local"/>';
                      }
                       var strApplet='<applet id="oApplet" codebase="'+codebase+'" code="'+code+'" archive="sdk-web.jar" width="1" height="1">'  
                               + ' <param name="cache_archive" value="sdk-web.jar"/>'
                               + ' <param name="cache_version" value="1.11.0.1"/>' 
                               + ' <param name="sdk-base-version" value="1.11.0.1"/>'
                               + ' <param name="userid" value="sdk-web"/>'
                               + ' <param name="mode" value="1"/>'
                               + ' <param name="autoCommit" value="true" />'
                               + ' <param name="signFunction" value="true" />'
                               + ' <param name="encryptFunction" value="false" />'
                           
                               + ' <param name="checkLibs" value="true"/>' 
                               + ' <param name="encodedFileCount" value="QTYDATA"/>'
                               + ' <param name="encodedFileId" value="IDDATA"/>'
                               + ' <param name="encodedFileParam" value="ENCDATA"/>'
                               + ' <param name="jspServer" value="'+action+'"/>'
                               + ' <param name="nextURL" value="${nextURL}"/>'
                  
                               + ' <param name="allowAddFiles" value="false"/>'
                               + ' <param name="allowViewFiles" value="true"/>'
                               + ' <param name="viewGui" value="false"/>'
                  
                               + ' <param name="detachedSignature" value="true"/>'
    
                               + ' <param name="useHashOnly" value="true"/>'
                           
                               + parametrosConfig
                               + parametrosPolitica
    
                               + ' <param name="colCount" value="1"/>'
                               + ' <param name="colName.0" value="Arquivo" />'
                               + ' <param name="colAlias.0" value="#arquivo" />'+arquivos+'</applet>';
                     
                     
                         try {
    			jQuery('#applet').html(strApplet);
    		     } catch (err) {}    
    
                         checkAppletStarted(configurar);
                 }
            </script>
    [/#macro]

<h3>v2.4.1.1 (12/12/2012)</h3> (siga.properties inalterado)
- ajustes em modelos .jsp

<h3>v2.4.1 (27/11/2012)</h3> (siga.properties inalterado)
- correção de bug no método getPadraoReferenciaInvertido()

<h3>v2.4 (22/11/2012)</h3>  (siga.properties inalterado)
- Inserção de nova macro no modelo geral (freemarker) `[complementoHEAD](#macro)[<h3>v2.3.2 (14/11/2012)</h3> (siga.properties inalterado)
- Correção de nullpointer
- Ajuste no hibernate

<h3>v2.3.1 (13/11/2012)</h3> (siga.properties inalterado)
- Inclusão de permissões no sigawf
- Alteração de modelos

<h3>v2.3 (12/11/2012)</h3> (siga.properties inalterado)
- Visualização da última anotação na página de lista de documentos
- Alteração no projeto siga-ext.jar

<h3>v2.2 (08/11/2012)</h3>([http://code.google.com/p/projeto-siga/downloads/detail?name=siga.properties.2.2.0&can=2&q= siga.properties.template](/#macro]`))<font color="red">alteração</font>
- Alteração de property. A property "jfrj.ambiente" deve ser renomeada para "ambiente"
    #--- Define o ambiente em que o sistema está sendo executado
    #--- Os valores possíveis são: desenv, homolo, treina e prod para os 
    #--- ambientes de desenvolvimento, homologação, treinamento e produção, respectivamente
    ambiente=desenv
- Inclusão do da cadeia do certificado AC_SERASA_JUS_V1 (Contribuição do TJBA)
- Ajuste no design dos botões "Assinar"

<h3>v2.1.6.3 (05/11/2012)</h3> (siga.properties inalterado)
- Correção de modelo de atesto

<h3>v2.1.6.2 (31/10/2012)</h3> (siga.properties inalterado)
- Correção de menus

<h3>v2.1.6.1 (31/10/2012)</h3> (siga.properties inalterado)
- Correção de charset no ExBL

<h3>v2.1.6 (31/10/2012)</h3> (siga.properties inalterado)

- Assinatura de documentos em lote
- Correção de modelos com cabeçalho cortado

<h3>v2.1.5 (30/10/2012)</h3> (siga.properties inalterado)

- inclusão da tag `<distributable/>` no descritor web.xml
- preparação dos modelos para habilitação definitiva da extensão PD4ML na SJRJ
- exige autenticação na url do applet

<h3>v2.1.4 (19/10/2012)</h3> (siga.properties inalterado)

- Alteração de cor de fundo para documentos físicos
- correções de pequenos bugs
- alterações no xstandard (vide  [commit](http://code.google.com/p/projeto-siga/source/detail?r=e73644bb4f43b24c1bb37069c753bf83f886d19b&name=2.1.4))
- ckeditor chamado via javascript e não mais por tag
- Alteração no oracle-ds.xml para reconectar com o banco de dados em caso de queda

    <autoReconnect>true</autoReconnect>
    <failOverReadOnly>false</failOverReadOnly>
    <maxReconnects>50</maxReconnects>
    <initialTimeout>5</initialTimeout>


<h3>v2.1.3 (15/10/2012)</h3> (siga.properties inalterado)

- Atualização da versão do editor de texto (ckeditor).
- Necessário fazer o deploy do arquivo [ckeditor.war](http://code.google.com/p/projeto-siga/downloads/detail?name=ckeditor.war) e undeploy do fckeditor.war
- Necessária a substituição da macro "editor" (das macros gerais) pelo seguinte código
    [#macro editor var titulo]
        [#if .vars[var]??]
            [#local v = .vars[var]/]
        [#else]
            [#local v = ""/]
        [/#if]
        [#if v != ""]
            [#local v = exbl.canonicalizarHtml(v, false, true, false, true)/]
        [#else]
            [#local v = '<p style="text-indent:2cm; text-align: justify">&nbsp;</p>'/]
        [/#if]
    
            <div>
            [#if titulo != ""]
                            <b>${titulo}</b>
            [/#if]
    
            [#if !gerar_formulario!false]
    
                <input type="hidden" name="vars" value="${var}" />
                <input type="hidden" id="desconsiderarExtensao" name="desconsiderarExtensao" value="${desconsiderarExtensao!'false'}" />
    
                            [#if ( (func.podeUtilizarExtensaoEditor(lotaTitular, doc.exModelo.idMod?number)!false)
                               && (!((desconsiderarExtensao == 'true')!false)) )]
    [#else]
                <textarea id="${var}" name="${var}">${v?html}</textarea>
    [/#if]
                <table class="entrevista" width="100%">
                    <tr>
                        <td></td>
                        <td colspan="3">
    
                            
                             
                            [#if ( (func.podeUtilizarExtensaoEditor(lotaTitular, doc.exModelo.idMod?number)!false)
                               && (!((desconsiderarExtensao == 'true')!false)) )]
                                 <input type="hidden" id="${var}" name="${var}" value="${v?html}">
                                [@extensaoEditor nomeExtensao=var conteudoExtensao=v/]
                            [#else]
                                
                                <script type="text/javascript">
    
    CKEDITOR.config.scayt_autoStartup = true;
    CKEDITOR.config.scayt_sLang = 'pt_BR';
    
    CKEDITOR.config.stylesSet = 'siga_ckeditor_styles';
    
    
    
    CKEDITOR.stylesSet.add('siga_ckeditor_styles',[
                                                   {
                                                	   name:'Título',
                                                	   element:'h1',
                                                	   styles:{
                                                		   'text-align':'justify',
                                                		   'text-indent':'2cm'
                                                			   }
                                                   },
                                                   {
                                                	   name:'Subtítulo',
                                                	   element:'h2',
                                                	   styles:{
                                                		   'text-align':'justify',
                                                		   'text-indent':'2cm'
                                                			   }
                                                   },
                                                   {
                                                	   name:'Com recuo',
                                                	   element:'p',
                                                	   styles:{
                                                		   'text-align':'justify',
                                                		   'text-indent':'2cm'
                                                			   }
                                                   }]);
    	CKEDITOR.config.toolbar = 'SigaToolbar';
     
    	CKEDITOR.config.toolbar_SigaToolbar =
    	[
    		{ name: 'styles', items : [ 'Styles' ] },
    		{ name: 'clipboard', items : [ 'Cut','Copy','Paste','PasteText','PasteFromWord','-','Undo','Redo' ] },
    		{ name: 'editing', items : [ 'Find','Replace','-','SelectAll','-','Scayt' ] },
    		'/',
    		{ name: 'basicstyles', items : [ 'Bold','Italic','Strike','-','RemoveFormat' ] },
    		{ name: 'paragraph', items : [ 'NumberedList','BulletedList','-','Outdent','Indent','-','JustifyLeft','JustifyBlock','JustifyRight' ] },
    		{ name: 'insert', items : [ 'Table','-','SpecialChar','-','PageBreak' ] },
    		{ name: 'document', items : [ 'Source' ] }
    	];
    
    
    CKEDITOR.replace( '${var}',
    	{
    		toolbar : 'SigaToolbar'
    	});
                                </script>
                                
                            [/#if]
    
                        </td>
                    </tr>
                </table>
            [#else]
                <br>${v}<br><br>
            [/#if]
        </div>
    [/#macro]

<h3>v2.1.2 (09/10/2012)</h3> 
- Inclusão da mensagem na página inicial informando a inclusão dos menus dos módulos de RH
- Ajuste do módulo Extensão Editor de Textos para funcionar com modelos em JSP. Para usuários da ferramenta XStandard como editor de textos, a macro extensaoEditor precisa estar como no código abaixo.
        [#macro extensaoEditor nomeExtensao="" conteudoExtensao=""]
              [#if nomeExtensao == ""]
                      [#local nomeExtensao = nomeExtensaoJsp!"" /]
              [/#if]
              [#if conteudoExtensao == ""]
                      [#local conteudoExtensao = conteudoExtensaoJsp!"" /]
              [/#if]
              [@XStandard nome=nomeExtensao conteudo=conteudoExtensao /]
        [/#macro]

<h3>v2.1.1.3 (08/10/2012)</h3> ([siga.properties.template](http://code.google.com/p/projeto-siga/downloads/detail?name=siga.properties.2.1.1.3&can=2&q=))

- Inclusão de menus dos sistemas de RH

- Inclusão de properties:
    #---- MENU ----
    #-- desenv ---
    siga.sgp.cad.[AMBIENTE].url	=	
    siga.sgp.lot.[AMBIENTE].url	=	
    siga.sgp.bnf.[AMBIENTE].url	=	
    siga.sgp.aq.[AMBIENTE].url	=	
    siga.sgp.trn.[AMBIENTE].url	=	

- Inclusão de permissões:
    SIGA;CAD: Módulo de Cadastro
    SIGA;LOT: Módulo de Lotação
    SIGA;BNF: Módulo de Benefícios
    SIGA;AQ: Módulo de Adicional de Qualificação
    SIGA;TRN: Módulo de Treinamento

v2.1.1.2###  ([siga.properties.template](http://code.google.com/p/projeto-siga/downloads/detail?name=siga.properties.2.1.1.2&can=2&q=))

- Correção no formulário de atesto de frequência

### v2.1.1.1

- pequenas correções
- adaptações para contornar bug https://issues.jboss.org/browse/JBDS-2047
- Adaptações para funcionar com o sigaRH
- Remoção de caracter inválido

### v2.1.1
- Adaptações "ver/assinar digitalmente" para macro de assinatura em lote

### v2.1.0

- Amplia o campo SIGLA_SERVICO para 35 caracteres
- Inclui nova permissão (INT_LDAP: Integrar ao Ldap)
- Possibilita o usuário escolher se troca ou não a senha de rede (Se integrado ao Ldap)

### v2.0.4

- Ao criar um novo usuário, marca a senha para sincronismo, caso o órgão tenha sincronismo com o AD.
- correção de segurança: acesso aos PDFs anexos requer login
- ajustes em modelo JSP
- Inclusão de properties:
    siga.cp.sinc.ldap.[ORGAO].[AMBIENTE].userPrincipalNameDomain
    siga.cp.sinc.ldap.[ORGAO].[AMBIENTE].mDBUseDefaults
    siga.cp.sinc.ldap.[ORGAO].[AMBIENTE].tempoLimiteSincSenha

### v2.0.3

- Cria funcionalidade para consultar o nível de acesso default para um órgão.

### v2.0.2

- Inclui assinatura de anexos em lote.<b>Apenas com assinador da CERTSIGN</b>
- Corrige a exibição do gráfico do sigawf
- Correção de bugs menores

### v2.0.1

- Inclui o modelo "Interno Importado Freemarker" no script de criação de banco de dados. <b>Somente para novas instalações do SIGA</b>
- Correção de bugs menores

### v2.0 (Nova interface)
Se você já usa uma versão anterior do SIGA leia o texto [migrando para a versão 2.0](Migracaov2#)
- Interface reformulada
- Modelo "Interno Importado" modificado para ser utilizado com o freemarker
- Aprimoramentos da extensão de aasinatura
- Introdução de captcha na autenticidade de documentos
- Ativação/desativação do Lucene via properties
- Inclusão de permissão configurável para assinatura digital (VBScript + Capicom e/ou Extensão)

### v1.2.9.4

- Instruções reabilitadas para resolver o problema da exception "Session is Closed"

### v1.2.9.3

- Correção de bug: "id to load..."
- Correção de bug: tratamento de exceção nos ThreadFilters

### v1.2.9.2

- Inibe a troca de senha do AD no "Esqueci minha senha"

### v1.2.9.1

- Correção de bug: Nullpointer exception ao ler o userPrincipal

### v1.2.9

- Inclusão de modelos do TRF2
- Ajustes nos ThreadFilters para melhorar a mensagem que é enviada por
email e reduzir a quantidade de emails enviados por exceção lançada.
- Inclusão do Boletim Interno da SJES
- Altera a url do módulo benefício
- Criado Webservice para buscar codigo de documento
- Criada propriedade (siga.lucene.ativo) para desabilitar o Lucene

### v1.2.8

- Melhorias Thread Filter CSV + Remoção do TransactionManager do Jboss
da classe HibernateUtil e adição do mesmo nos ThreadFilters Hibernate"TF", Ex"TF" e Wf"TF"
- Melhorias do log CSV
- Correção da exibição do erro "Session is closed"

### v1.2.7

- Correção de tela branca ao disparar exceção
- Permite que dois (2) administradores possam trocar a senha.
- Verificação de permissão de administrador em podeTrocaSenha
- Inclusão do Jar do sigalog4j responsavel por formatar o layout do csv gerado para registrar o tempo de cada request.
- Altera os métodos de GET para POST na troca de senha
- Desativas todas as contagens de tamanho de PDF tanto para documentos físicos quanto digitais
- Retorna para versão antiga o método getNumeroDePaginasParaInsercaoEmDossie() da classe `ExArquivo`
- Alteração de `BeanUtils` para `PropertyUtils`
- Alteração do nome do botão para Assinar Despacho para Assinar Transferir, quando a movimentação for Despacho com Tranferência.
- Inibição da configuração "Somente Leitura" para serviços de diretório.
- Remoção de arquivo do projeto extinto "importarXML"
- Inclusão das configurações de acesso aos serviços (self-service)
- Alteração para limitar o número de caracteres digitados no despacho curto,manlength 400.
- Substituição do textfield pelo textarea no despacho curto, para atender aos usuários, que disseram terem dificuldade ao escrever, porque não viam o início da digitação na caixa de texto.
- Alterações para permitir que um usuário possa transferir quando ele for o atendente do documento, mesmo que ele não esteja na lotação do documento, e para não permitir que o documento seja recebido após ter sido transferido para um órgão externo, inclusive no caso de despacho com transferência externa.
- Alteração para não permitir que o documento seja recebido após ter sido transferido para um órgão externo, inclusive no caso de despacho com transferência externa.
- Redirecionamento para url digitada após o login
- Melhora mensagem quando dá erro na geração de rtf para DJE.

### 1.2.6
- Corrige erro de data futura quando um documento é editado
- Inclusão de mensagem de base de teste na troca de senha
- Força o cadastrante a reinformar sua própria senha.
- Corrigir tabelas lado a lado no HTML
- Inclusão do serviço SIGA: Sistema Integrado de Gestão Administrativa;GI: Módulo de Gestão de Identidade;DEF_SENHA: Definir Senha ao trocar a senha
- Eliminação da seleção de órgão. A detecção do órgão passou a ser pelo SESB_PESSOA.
- Retirado opcao SEGRA, mas as referencias não foram retiradas.
- Aumento do tamanho dos campos de id_forma_doc de 3 para 15
- Alteração de texto para compatibilizar com flyway
- Corrige método que verifica se um anexo pode ser cancelado.
- Inclusão de destinatários extras ao sincronizar com LDAP
- Boletim Interno da SJES
- Ajustar alterações (Anexo pendente de assinatura):
- Não gerar marca para o responsável quando houver.
- Não permitir juntada de documento com anexo pendente de assinatura.
- Novo certificado da Certisign.
- Inclusão de exceptions de auxiliares inválidos
- Inclusão de parâmetro no método "criar identidade" para permitir que senha criada uma identidade com uma senha pré-definida
- Correção dos métodos 1 e 2 em "Sou um novo usuário"
- Inclusão de seleção de órgão ao trocar senha para verficar integração com AD.

### v1.2.5
- Senhas não são mais gravadas no BD
- Substituição de getPessoaAtual() por getDpPessoa() em atualizarLDAP
- Métodos de geração de senha retorna a senha gerada
- Ultimas Alterações referentes a adicionar o log.error nos `ThreadFilters`

### v1.2.4
- Evita duplo clique na tela de transferência de documento.
- Calcula o número de páginas em um documento ou movimentação quando não encontrado.Este problema acontece em documentos antigos que foram produzidos antes da função de calcular o número de páginas para dossiê.
- Inclusão do Jquery para evitar duplo clique.
- Ajuste de parâmetros para integracao com AD
- Acrescentar a palavra Conferência na marca Anexo pendente de assinatura.
- Inclusão da chamada do método podeCancelarAnexo no método podeCancelarMovimentacao para não aparecer o link Desafazer Anexação indevidamente no exibe.jsp.
- Alteração do método `escreverForm()/ExDocumentoAction`, para preservar o cadastrante do ambiente.

### v1.2.3
- Buscar dp_pessoa atual para enviar email em caso de movimentações.
- Incluída "conferência" na msg de transferencia não permitida por anexo pendente de assinatura
- Alteração do método duplicar para permitir a duplicação de processos administrativos que não têm o subscritor.
- Inclusão de sets protected para que subclasses possam definir os parâmetros servidor e url
- Alteração de caminho properties ldap
- Alteração do método lerForm(), em `ExDocumentoAction.java`, para que este método não altere a lotação do cadastrante.
- Adequação para refletir exclusão de movimentação

### v1.2.2
- Corrige o método que verifica se uma documento foi assinado por todos os subscritores
- Alteração do método "podeFinalizar" em ExCompetenciaBL.java, para não permitir finalizar um documento que esteja em uma lotação já extinta.
- Inclusão do projeto siga-autenticidade
- Não permitir transferência de doc. com anexo pendente de assinatura
- Corrigido campo conteúdo na pesquisa de documentos.
- Nova marca anexo pendente de assinatura
- Alteração do método duplicarDocumento em EXbl.java, incluindo o método getPessoaAtual em novoDoc.setLotaSubscritor e novoDoc.setSubscritor.
- Inclusão do método getPessoaAtual, para "pegar" a ultima pessoa válida quando da duplicação de um documento.
- Inclusão de assinatura da Receita Federal
- Alteração para permitir cancelar um documento vinculado, com inclusão do método "podeCancelarVinculacaoDocumento".
- Não permitir que documentos com anexos pendentes de assinatura sejam transferidos
- Obriga assinatura do(s) anexo(s) na transferência do documento.
- Obriga o documento a ser assinado por todos os subscritores antes da primeira transferência.

### v1.2.1
- Volta a exibir o dossiê na 1ª página em vez da última.
- Ajuste de parâmetos no siga.properties
- Alteração para pemitir o cancelamento do perfil de uma lotação no documento (gestora,interessada).
- Alteração para permitir excluir interessado.
- Inclusão do método isAssinada() em `ExMovimentação`
- Inclusão do marcador Anexo_pendente_de_assinatura
- Alterados de protect para public os métodos getPrefixo módulo

### v1.2.0
- Inclusão de data do documento externo original
- Cria link para o final da página de exibe processo

### v1.1.2
- Correçao bug ao clicar em prosseguir
- Visualização de TMP para interessado/gestor e possibilidade de cadastrar lotação como interessado/gestor

### v1.1.1
- Possibilita uso do resumo  - provisório
- Renomeado o projeto ImportarXML para siga-cp-sinc
- Movidos os componentes escpecíficos do AD para o projeto siga-cp-sinc-ext-ldap
- Documento só pode ser transferido se assinado por todos os signatários.
- Correção do gráfico do fluxo (siga-wf) que não estava sendo exibido
- Inclusão de certificado Certisign
- Remoção de views do BD não utilizadas pelo SIGA
- Configurações tipo 29, necessárias para o funcionamento do link "Cancelar" com alguns tipos de movimentação (2, 5, 6, 7, 8, 44),
- Extraídas as funções de sincronizar ldap para o projeto siga-cp-sinc-ldap
- Correção de falhas geradoras de inconsistência
- Alteração de visibilidade do getPrefixoModulo
- Exportação de bibliotecas do importarXML
- Ajuste dos parâmetros para ler do arquivo siga.properties
- Remoção de referência "hard-coded" ao bd
- Criar perfil de lotação para interessado/gestor
- Conversor padrao quando nao houver extensoes habilitadas.

### v1.1 [como instalar?](InstalacaoSIGA#)
- Correção bug assinatura digital
- Boletim Interno TRF2
- Aumento do tamanho do id_forma_doc de 2 para 3
- Ajuste de comentários e remoção da tabela EX_DOCUMENTO_INT (desnecessária)
- Inclusão de integridade referencial
- Remoção de espaço em branco no insert
- Correção de falhas geradoras de inconsistência
- Pequenas correções
- Ajuste cherset UTF-8
- Correção de `NullPointerException`
- Inclusão de CP_ORGAO_USUARIO que tenham possibilidade de algum código referenciado diretamente no código-fonte
- Divisão do script por schema
- Inibição do cache, pois ao trocar a senha as identidades são lidas de modo inconsistente.
- Inclusão de modelos com Freemarker
- Disponibilização do script para geração do banco de dados
- Interface de extensão aprimorada

### v1.0
- Remoção dos DTDs do DWR que fazem as validações do eclipse serem lentas
- Inclusão da cadeia de certificados AC_RAIZ_ICPBRASIL_V2
- Retirada do tratamento de páginas que não necessitam de userPrincipal.
- Versão inicial com código fonte aberto