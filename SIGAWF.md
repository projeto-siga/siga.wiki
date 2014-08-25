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

## Referências

- [Manual Jbpm 3](http://docs.jboss.com/jbpm/v3.2/userguide/html_single/)
- [Manual de procedimento do SIGA-WF](https://projeto-siga.googlecode.com/files/WFManualDeProcedimentoV2.doc)
- [Estudo de caso de aplicação de workflow](https://docs.google.com/file/d/0B3wJnNJHxdaiNFBHb1REWDBpX28)