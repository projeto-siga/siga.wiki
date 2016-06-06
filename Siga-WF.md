
# Introdução

Esta página explica alguns detalhes do funcionamento do siga-wf. Recomenda-se consultar as seguintes fontes:

- [Manual Jbpm 3](http://docs.jboss.com/jbpm/v3.2/userguide/html_single/)
- [Manual de procedimento do SIGA-WF](https://projeto-siga.googlecode.com/files/WFManualDeProcedimentoV2.doc)
- [Estudo de caso de aplicação de workflow](https://docs.google.com/file/d/0B3wJnNJHxdaiNFBHb1REWDBpX28)

# Documentação Técnica

- Para acessar a documentação técnica do Siga-Wf, [clique aqui](https://github.com/projeto-siga/siga/wiki/Siga-WF-Documenta%C3%A7%C3%A3o-T%C3%A9cnica)

# Perguntas e respostas

## Como inserir ou atualizar um fluxo no Siga-Wf? 

- Pode ser usada uma ferramenta como o plugin GPD, para o Eclipse. A ferramenta deve estar configurada para fazer deploy da definição do processo apontando para a URL que direciona para o UploaderServlet, do Siga-Wf (.../sigawf/upload). O endereço completo dependerá da configuração do ambiente. Isso guardará, na base de dados do Siga-Wf, a nova definição. Após isso, deverão ser associados os atendentes às tarefas do processo, pela interface do sistema.

## Como são definidos os atendentes das tarefas?

- Após ter sido feito o deploy da definição do processo, acessa-se a opção Ferramentas -> Designar Tarefas para se definir o executor de cada tarefa, que não necessariamente é uma lotação - pode ser um papel, por exemplo, o o gestor do processo do Siga-Doc. Nesse caso, quando o processo do Siga-Doc for assinado e o workflow for disparado, será verificado quem é o o gestor. Esse valor será então inserido na instância do processo do workflow. Assim, se, no fluxo, uma equipe é dona de uma tarefa, ou é porque o gestor do processo usou esse recurso para defini-la como tal, seja diretamente ou por meio de um papel referenciado pelo fluxo. 
- Uma observação é que, se a definição da equipe atendente da tarefa não for feita, ocorrerá erro ao instanciar o processo do workflow (etapa que ocorre no momento da assinatura do processo no Siga-Doc). 
- Além da pré-definição da lotação atendente, quando uma pessoa acessa uma tarefa e clica em Prosseguir, ela é marcada como a responsável por aquela tarefa. Se o fluxo retornar àquele ponto, a pessoa já será automaticamente aceita pelo Siga-Wf como a atendente. 

## É possível estabelecer os atendentes das tarefas diretamente na definição do processo?

- Seria possível fazer essa associação na própria definição do processo, mas isso o tornaria menos flexível, restrito a um ambiente organizacional específico. Então, não é recomendável fazer essa definição estática, mas sim pela interface do sistema, após ter sido feito o deploy da definição do processo.

## Um documento cujo fluxo já está em andamento é afetado pelas alterações na definição do processo?

- Não. Quando uma instância de um processo inicia, ela prossegue usando a mesma definição de processo até o seu fim. Apenas os fluxos iniciados a partir do momento em que a definição for alterada correrão sob a nova definição.

## É possível dar andamento em tarefa de outra pessoa?

- Sim, desde que a tarefa esteja com outra pessoa da mesma lotação. Basta, na página inicial, acessar as tarefas cujo atendente é a lotação e clicar em Prosseguir. 

## É possível associar um fluxo a um processo do Siga-Doc já existente? 

- Sim, por meio da opção Procedimentos -> Iniciar. Ao usar esse recurso, será necessário, na execução do primeiro nó do fluxo, informar o número do processo do Siga-Doc ao qual o processo ficará associado. 

## Há processos físicos vinculados ao workflow?

- Não, visto que o uso do workflow implica transferência automática de documentos, o que não se adequa à realidade física.

## É possível designar uma tarefa para outra equipe?

- Qualquer pessoa de uma equipe designada para atender a uma tarefa pode direcionar a tarefa para outra equipe. Inicialmente, essa designação podia ser feita apenas na vertical, ou seja, apenas para lotações acima ou abaixo na hierarquia. A partir de uma certa versão, essa restrição foi eliminada, de modo que é possível designar uma tarefa para qualquer lotação. isso pode ser feito na tela que exibe a tarefa (exibida clicando-se sobre a tarefa na página inicial ou na tarja da parte superior da tela de exibição de um processo do Siga-Doc).

## O que significa, no Siga-Wf, o estado Aguardando Andamento?

- Uma tarefa aparece nesse estado, na tarja do Siga-Wf exibida no processo do Siga-Doc, quando o responsável pela tarefa ainda não está definido, mesmo já estando a tarefa designada para uma equipe. Diferentemente do que ocorre no Siga-Doc, as tarefas Aguardando Andamento não aparecem com essa descrição no quadro do Siga-Wf, na página inicial.