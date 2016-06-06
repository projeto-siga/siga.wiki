
# Introdução

Esta página explica alguns detalhes do funcionamento do siga-wf


Iniciou numa versão do processo, vai até o final. Orlando notifica o povo quando altera o processo e faz deploy
jpdl gpd - 
tarefa é definida pruma pessoa quando ela entra na tarefa e clica no Prosseguir. Na próxima vez que o fluxo voltar praquele ponto, o sistema já diz que aquela pessoa é atendente

# Perguntas e respostas

## Como inserir ou atualizar um fluxo no Siga-Wf? 

- Pode ser usada uma ferramenta como o plugin GPD, para o Eclipse. A ferramenta deve estar configurada para fazer deploy da definição do processo apontando para a URL que direciona para o UploaderServlet, do Siga-Wf (.../sigawf/upload). O endereço completo dependerá da configuração do ambiente. Isso guardará, na base de dados do Siga-Wf, a nova definição. Após isso, deverão ser associados os atendentes às tarefas do processo, pela interface do sistema.

## Como são definidos os atendentes das tarefas?

- Após ter sido feito o deploy da definição do processo, acessa-se a opção Ferramentas -> Designar Tarefas para se definir o executor de cada tarefa, que não necessariamente é uma lotação - pode ser um papel, por exemplo, o o gestor do processo do Siga-Doc. Nesse caso, quando o processo do Siga-Doc for assinado e o workflow for disparado, será verificado quem é o o gestor. Esse valor será então inserido na instância do processo do workflow. Assim, se, no fluxo, uma equipe é dona de uma tarefa, ou é porque o gestor do processo usou esse recurso para defini-la como tal, seja diretamente ou por meio de um papel referenciado pelo fluxo. 
- Uma observação é que, se a definição da equipe atendente da tarefa não for feita, ocorrerá erro ao instanciar o processo do workflow (etapa que ocorre no momento da assinatura do processo no Siga-Doc). 

## É possível definir os atendentes das tarefas diretamente na definição do processo?

Seria possível fazer essa associação na própria definição do processo, mas isso o tornaria menos flexível, restrito a um ambiente organizacional específico. Então, não é recomendável fazer essa definição estática, mas sim pela interface do sistema, após ter sido feito o deploy da definição do processo.

## Os documentos cujo fluxo já está em andamento são afetados pelas alterações na definição do processo?

- Não. Quando uma instância de um processo inicia, ela prossegue usando a mesma definição de processo até o seu fim. Apenas os fluxos iniciados a partir do momento em que a definição for alterada correrão sob a nova definição.

## È possível dar andamento em tarefa de outra pessoa?

Sim, desde que a tarefa esteja com outra pessoa da mesma lotação. Basta, na página inicial, acessar as tarefas cujo atendente é a lotação e clicar em Prosseguir. 

## É possível associar um fluxo a um processo do Siga-Doc já existente? 

- Sim, por meio da opção Procedimentos -> Iniciar. Ao usar esse recurso, será necessário, na execução do primeiro nó do fluxo, informar o número do processo do Siga-Doc ao qual o processo ficará associado. 

## Há processos físicos vinculados ao workflow?

- Não, visto que o uso do workflow implica transferência automática de documentos, o que não se adequa à realidade física.

## É possível designar uma tarefa para outra equipe?
- Qualquer pessoa de uma equipe designada para atender a uma tarefa pode direcionar a tarefa para outra equipe. Inicialmente, essa designação podia ser feita apenas na vertical, ou seja, apenas para lotações acima ou abaixo na hierarquia. A partir de uma certa versão, essa restrição foi eliminada, de modo que é possível designar uma tarefa para qualquer lotação.
