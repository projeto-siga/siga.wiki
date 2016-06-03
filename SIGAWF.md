# Explica funcionamento do workflow

# Introdução

Página que explica alguns detalhes do funcionamento do siga-wf


# Detalhes

## Como o modelo sec.jsp (Solicitação Eletrônica de Contratação) criar um workflow após a assinatura?

- Através da [chamada](https://code.google.com/p/projeto-siga/source/browse/sigaex/WebContent/paginas/expediente/modelos/sec.jsp#127) da tag [mod:assinatura](https://code.google.com/p/projeto-siga/source/browse/sigaex/WebContent/WEB-INF/tags/mod/assinatura.tag)

## E como modelos em freemarker podem chamar o siga-wf?

- Definindo a macro pre_assinatura no modelo geral que é processada em [ExMovimentacaoAction.java](https://code.google.com/p/projeto-siga/source/browse/sigaex/src/br/gov/jfrj/webwork/action/ExMovimentacaoAction.java#1077)

    [#macro pre_assinatura]
        [#if gerar_pre_assinatura!false]
            [#nested]
        [/#if]
    [/#macro]

## Como chamar um webservice do SIGA-DOC a partir do SIGA-WF

- Insira um elemento evento em um Task Node

    		<event type="node-leave">
    			<script name="Arquivar">
    				br.gov.jfrj.siga.Service.getExService().arquivarCorrente(doc_a,
    				null, null);
    			</script>
    		</event>
    

## Como criar métodos (funções/rotinas) que podem ser chamadas a partir de uma definição de processos?

- Através da classe [WfFunctionMapper.java](https://code.google.com/p/projeto-siga/source/browse/siga-wf/src/br/gov/jfrj/siga/wf/util/WfFunctionMapper.java)


## Como o siga-wf sabe resolver os e-mails das pessoas/lotações?

- Através da classe [WfAddressResolver.java](https://code.google.com/p/projeto-siga/source/browse/siga-wf/src/br/gov/jfrj/siga/wf/util/WfAddressResolver.java)

## Como o siga-wf sabe quem deve executar a tarefa?

- Através da classe [WfAddressResolver.java](https://code.google.com/p/projeto-siga/source/browse/siga-wf/src/br/gov/jfrj/siga/wf/util/WfAssignmentHandler.java)

## Como o siga-wf sabe quem é o titular e o cadastrante do processo?

- No momento da criação da instância do processo WfBL.createProcessInstance() são defindas as variáveis :
    wf_cadastrante
    wf_lota_cadastrante
    wf_titular
    wf_lota_titular

# Como verificar se um processo do Siga-Doc já fez parte de um workflow?

- A tabela SIGAWF.JBPM_PROCESSINSTANCE (usuário sigawf_con) deve ser consultada. Para isso, primeiro, é preciso recuperar o id do processo na tabela JBPM_VARIABLEINSTANCE. O campo processinstance_ recupera o identificador do procedimento. Os campos start_ e end_ da tabela JBPM_PROCESSINSTANCE indicam a data de início e fim do procedimento. Para listar todas as tarefas do procedimento e suas respectivas datas de início e fim, a tabela SIGAWF.JBPM_TASKINSTANCE deve ser consultada. O campo actorid indica quem executou a tarefa. Exemplo de consulta para o processo JFRJ-2014-EOF/00339: 
select {{{*}}} from SIGAWF.JBPM_VARIABLEINSTANCE where STRINGVALUE_ like ‘%JFRJ%EOF%00339%’; select {{{*}}} from SIGAWF.JBPM_PROCESSINSTANCE where id_ = 241185; select {{{*}}} from SIGAWF.JBPM_TASKINSTANCE where procinst_ = 241185; Caso o procedimento tenha sido encerrado, o campo end_ da tabela JBPM_PROCESSINSTANCE estará preenchido. A data da última tarefa do procedimento contante na tabela JBPM_TASKINSTANCE será igual à data de encerramento do procedimento. Além disso, o campo actorid conterá a matrícula do usuário que encerrou o procedimento (workflow). Obs: Se os milisegundos da data estão todos zerados, provavelmente o encerramento foi feito manualmente pela SESIA a pedido do usuário. [[/sigagc/app/listar?filtro.pesquisa=true&filtro.tag.sigla=SIGAWF|#SIGAWF]][[/sigagc/app/listar?filtro.pesquisa=true&filtro.tag.sigla=Encerramento|#Encerramento]][[/sigagc/app/listar?filtro.pesquisa=true&filtro.tag.sigla=Associacao|#Associacao]] 

## Referências

- [Manual Jbpm 3](http://docs.jboss.com/jbpm/v3.2/userguide/html_single/)
- [Manual de procedimento do SIGA-WF](https://projeto-siga.googlecode.com/files/WFManualDeProcedimentoV2.doc)
- [Estudo de caso de aplicação de workflow](https://docs.google.com/file/d/0B3wJnNJHxdaiNFBHb1REWDBpX28)