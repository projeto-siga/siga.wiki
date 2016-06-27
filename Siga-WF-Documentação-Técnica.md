# Siga-Wf: Documentação Técnica

## Introdução

Esta página dá detalhes técnicos a respeito do Siga-Wf. Caso queira visualizar a documentação para o usuário, acesse [esta página](https://github.com/projeto-siga/siga/wiki/Siga-WF).

## Conceitos

- JPDL: linguagem baseada em XML usada para definir os processos ([documentação jPDL](https://docs.jboss.org/jbpm/v3/userguide/jpdl.html))
- Node: Caixa com uma atividade a ser executada por um sistema, seja manual ou automático. Um node poderia também iniciar um outro proceso, embora esse recurso não seja usado no Siga-Wf
- Task Node: Caixa a ser executada por um ser humano. Existem também outros tipos de node, como mail-node, action-node, entre outros. Pode-se também criar tipos personalizados de nodo, plugando-se funcionalidades. 
- Task: é uma tarefa, produzida por um task node (embora possa ser produzida por outros meios). Sempre é executada por humanos. Um task node pode possuir mais de uma task. Nesse caso, o fluxo prossegue, saindo da task node, quando essas várias tasks componentes são executadas. 
- Decision node: representa uma decisão tomada pelo sistema. Não por uma pessoa pois, nesse caso, seria uma task node com duas saídas.
- Start state: ponto inicial do processo. É um node, que pode conter uma task. No Siga-Wf, essa task contém a informação de quem iniciou o processo do workflow, ou seja, quem assinou o processo do Siga-Doc. 
- Pooled Actors: tabela associada à task instance que indica os possíveis executores de uma tarefa. 
- Token: representa a execução do processo. Um token transita pelo fluxo e pode conter variáveis (assim como as variáveis do processo). O gestor define as variáveis do processo ao montar o gráfico usando a JPDL e também faz referência a elas em outros pontos do arquivo XML. Essa operação é, naturalmente, sujeita a erros. Um token pode se dividir, nos forks, embora não usemos esse recurso no Siga-WF.
- Swimlane: é um agrupamento de nodes. Quando uma das tarefas é alocada a uma pessoa (ou seja, é definido o actorID), o workflow memoriza a pessoa alocada, de modo que, caindo novamente o token cair numa outra task do mesmo swimlane, o actorID é o mesmo. 
- Event: Dentro de uma task pode haver um event (node-live, por exemplo, representando o momento da saída do nodo). Um event pode executar um script. Ver processDefinition.xml. É possível também inserir uma tag <action>, dentro da definição de uma transição.

## Estrutura

O Siga-Wf consiste num conjunto de classes que encapsulam a ferramenta JBPM3 (Edson: incluir link) e em tabelas geradas ([clique aqui para ver o script]((https://github.com/projeto-siga/siga/blob/master/siga-wf/src/main/resources/db/migration/SIGAWF_UTF8_V1_0__Description.sql))) para uso por essa ferramenta. Além das tabelas do JBPM3, foram criadas também as tabelas [WF_CONFIGURACAO](https://github.com/projeto-siga/siga/blob/master/siga-wf/src/main/java/br/gov/jfrj/siga/wf/WfConfiguracao.java) e [WF_CONHECIMENTO](https://github.com/projeto-siga/siga/blob/master/siga-wf/src/main/java/br/gov/jfrj/siga/wf/WfConhecimento.java).

No diretório [siga-wf/tools](https://github.com/projeto-siga/siga/tree/master/siga-wf) está o pacote com todos os artefatos do JBPM3 baixados (manual, bibliotecas não importadas pelo Siga, código fonte do JBPM3, arquivos-modelo de configuração e também, na pasta db, o código SQL usado como base para o script acima. 

## Funcionalidades do Siga-Wf

### Elaboração de Fluxos

A classe UploadServlet recebe o pacote com os dados do processo a ser incluso no sistema. É feita então uma chamada para JBPM, que gera o process definition (Edson: link). Com base em mapeamentos do Hibernate feitos pelo JBPM (o JBPM depende do Hibernate), as entradas são criadas nas tabelas, especialmente JBPM_PROCESSDEFINITION. 

O controle de versão das definições de processo é feito com base no nome do processo, definido no arquivo XML com a definição enviado para o servlet, e num número de versão sequencial.

### Definição de Tarefas

A associação das tarefas à definição do processo, feita por meio da tela Ferramentas -> Designar Tarefas, é armazenada como WfConfiguracao, ligando cada processo/tarefa à pessoas, lotação ou expressão definida como atendente.

Se uma pessoa for definida como atendente designada de uma tarefa, ela será automaticamente atribuída como actorId (Edson: link) (não só inclusa nos pooled actors (Edson: link)) das task instances geradas para a tarefa.

### Iniciação de Processos

**Chamada por JSP**

Um exemplo de disparo do processo do Siga-Wf pelo Siga-Doc está no modelo sec.jsp (Solicitação Eletrônica de Contratação), que cria um workflow após a assinatura através da [chamada](https://github.com/projeto-siga/siga/blob/master/sigaex/src/main/webapp/paginas/expediente/modelos/sec.jsp) da tag [mod:assinatura](https://github.com/projeto-siga/siga/blob/master/sigaex/src/main/webapp/WEB-INF/tags/assinatura.tag)

**Chamada por Freemarker**

Os modelos em freemarker podem chamar o siga-wf definindo a macro pre_assinatura no modelo geral, que é processada em [ExMovimentacaoController.java](https://github.com/projeto-siga/siga/blob/master/sigaex/src/main/java/br/gov/jfrj/siga/vraptor/ExMovimentacaoController.java)
```
    [#macro pre_assinatura]
        [#if gerar_pre_assinatura!false]
            [#nested]
        [/#if]
    [/#macro]
```

**Criação do processo do Siga-Wf**

A criação de processos no Siga-Wf dá origem (Edson: link) ao registro correspondente nas tabela JBPM_PROCESSINSTANCE.

No momento da criação da instância do processo WfBL.createProcessInstance() são defindas as variáveis wf_cadastrante, wf_lota_cadastrante, wf_titular e wf_lota_titular, que armazenam a informação sobre o cadastrante e o titular do processo.

**Localização de processos iniciados**

Para se encontrar um processo a partir de um documento do Siga-Doc, a tabela SIGAWF.JBPM_PROCESSINSTANCE deve ser consultada. Para isso, primeiro, é preciso recuperar o id do processo do Siga-Doc na tabela JBPM_VARIABLEINSTANCE. Caso não haja resultados, o workflow não foi iniciado para o processo do Siga-Doc. O campo processinstance_ recupera o identificador do procedimento. Os campos start_ e end_ da tabela JBPM_PROCESSINSTANCE indicam a data de início e fim do procedimento. Para listar todas as tarefas do procedimento e suas respectivas datas de início e fim, a tabela SIGAWF.JBPM_TASKINSTANCE deve ser consultada. O campo actorid indica quem executou a tarefa. Exemplo de consulta para o processo JFRJ-2014-EOF/00339: 

	`select *`
	`from SIGAWF.JBPM_VARIABLEINSTANCE `
	`where STRINGVALUE_ like ‘<código do processo do Siga-Doc>’; `

	`select * from SIGAWF.JBPM_PROCESSINSTANCE `
	`where id_ = NNNNN;` 

	`select * `
	`from SIGAWF.JBPM_TASKINSTANCE `
	`where procinst_ = NNNNN;`

Caso o procedimento tenha sido encerrado, o campo end_ da tabela JBPM_PROCESSINSTANCE estará preenchido. A data da última tarefa do procedimento contante na tabela JBPM_TASKINSTANCE será igual à data de encerramento do procedimento. Além disso, o campo actorid conterá a matrícula do usuário que encerrou o procedimento (workflow). 
- Obs: Se os milisegundos da data estão todos zerados, provavelmente o encerramento foi feito manualmente a pedido do usuário. 

### Execução de Tarefas

**Criação e alocação da tarefa**

O Siga-Wf, através da classe [WfAssignmentHandler.java](https://github.com/projeto-siga/siga/blob/master/siga-wf/src/main/java/br/gov/jfrj/siga/wf/util/WfAssignmentHandler.java), associa as tarefas às pessoas e lotações. Essa classe, que estende um handler do JBPM, é chamada quando uma tarefa é criada. Nessa classe, o actorID é associado a um usuário do Corporativo. No arquivo [jbpmcfg.xml](https://github.com/projeto-siga/siga/blob/master/siga-wf/src/main/resources/jbpm.cfg.xml) fica a definição de que essa é a classe a ser usada como Handle.

Quando cada tarefa é instanciada, o pooled actors é preenchido. Quando uma task instance é criada, o pooled actors é definido com a informação de todas as pessoas da lotação designada, ou seja todos os possíveis atendentes da tarefa. Quando um deles clica no botão Prosseguir (ou Pegar), o actorId da task instance é preenchido, referenciando a pessoa que clicou. 

Não existe o conceito de lotação no JBPM3, para a qual tarefas possam ser alocadas. O que o método [getTaskList] (https://github.com/projeto-siga/siga/blob/master/siga-wf/src/main/java/br/gov/jfrj/siga/wf/bl/WfBL.java) faz é passar os actorIDs e obter as tarefas alocadas pra essas pessoas. Wf não tem o conceito de lotação. É necessário passar a lista de actorIDs.

**Acesso às variáveis**

As variáveis definidas no process definition não ficam visíveis ao usuário; são apenas internas. Seus valores, acessados alterados pelas tasks, são obtidos invocando-se o execution context, do process definition. (Edson: link)

**Geração dos campos da tela de exibição da tarefa**

Cada um dos task nodes dá origem a uma tela (/sigawf/app/task, baseada em [task.jsp] (https://github.com/projeto-siga/siga/blob/master/sigawf/src/main/webapp/WEB-INF/page/app/task.jsp)). Para cada saída possível do node, há um botão de confirmação. Quando há uma variável na tarefa que pede o número de um documento, é exibido um campo Seleção na tela. Essa tela possui também uma seção "Comentários", que lista as wftaskinstances anteriores, uma parte contendo campos para definição da pessoa responsável (actorId) e da lotação (pooled actors), e uma área que permite referenciar um conhecimento contendo orientações ao usuário sobre como executar a tarefa.

**Comentários**

Os comentários feitos durante a execução da task são armazenados na tabela JBPM_COMMENT. A seção que lista os comentários já realizados traz informações baseadas nas task instances anteriores e nessa tabela. (Edson: link)

**Término da tarefa**

Conforme mencionado acima, os botões exibidos para término da task (e passagem à task seguinte) são gerados conforme as saídas predefinidas para o nodo. Quando o botão é pressionado, o Siga-Wf obtém a transição associada ao botão (o que já causou erros de encoding, visto que o teste é feito pelo nome). (Edson: link)

**Chamada aos outros módulos do Siga a partir do Siga-Wf**

Durante a transição, é verificado, via webservice, se o documento correspondente no Siga-Doc pode ser transferido. (Edson: link) A não ser que haja predefinição na task de que a transição não implicará transferência automática do documento. É possível também arquivar um documento do Siga-Doc automaticamente. (Edson: link)

Em adição à chamada ao Siga-Doc por webservice no código Java que realiza a transição de nodos, pode haver, na própria definição do nodo, no arquivo xml, uma chamada ao Siga-Doc por webservice. Chamadas desse tipo são feitas inserindo-se um elemento evento em um Task Node
    		<event type="node-leave">
    			<script name="Arquivar">
    				br.gov.jfrj.siga.Service.getExService().arquivarCorrente(doc_a,
    				null, null);
    			</script>
    		</event>
Nesse ponto do código, poderia ser feita também uma chamada para uma função do [WfFunctionMapper.java](https://code.google.com/p/projeto-siga/source/browse/siga-wf/src/br/gov/jfrj/siga/wf/util/WfFunctionMapper.java) (definido no arquivo jbpm.xml). 

**Retorno à mesma tarefa**

Caso a mesma tarefa torne a ser executada (em razão de o fluxo levar o token novamente à mesma tarefa num momento futuro da tramitação), outro task instance será criado, e o actorId *não* estará definido conforme a task instance anterior da mesma tarefa. Uma exceção a essa regra está relacionada ao uso de swimlanes. Caso a tarefa faça parte de uma swimlane, as variáveis pooled actors e actorId serão definidas na swimlane, não na task instance. Haveria a possibilidade de a definição ser feita na task instance, caso em que as variáveis da swimlane seriam desconsideradas. Mas o Siga-Wf não faz uso desse recurso.

**Tarefas do processo ainda não executadas**

É possível  identificar as tarefas que ainda não foram executadas no Siga-Wf, por meio do código abaixo:
- `select *`
`from SIGAWF.JBPM_TASKINSTANCE `
`where actorid_ is null;`

**Mudança da sigla de uma lotação durante a execução de um processo**

Quando o processo é instanciado, o Siga-Wf já acessa as configurações e verifica se alguma das lotações definidas como atendentes do processo deixou de existir no Corporativo. Mas quando uma lotação tem a sigla alterada no meio da execução do processo, ocorre erro ao exibir a tarja do workflow dentro de um documento. Nesse caso, além de atualizar a definição dos atendentes por meio da tela Designar Tarefas, é necessário executar queries para atualizar as tarefas dos processos já iniciados, conforme a seção abaixo. 

### Notificações periódicas

O WfJobExecutor (que estende JobExecutor, do JBPM3) é um servlet que executa automaticamente quando a aplicação é instalada no servidor. Essa classe abre threads que verificam, periodicamente, a existência de tasks cujo conteúdo inclui envio de e-mail após ter-se passado determinado período. 

No arquivo jbpm.xml, fica definida a classe WfMail como responsável por essas notificações. Para cálculo do tempo decorrido, existe uma property no formato jbpm.business.cal.prop, que define os feriados e horários de expediente.

O Siga-Wf resolve os e-mails das pessoas e lotações por meio da classe [WfAddressResolver.java](https://code.google.com/p/projeto-siga/source/browse/siga-wf/src/br/gov/jfrj/siga/wf/util/WfAddressResolver.java)