
# Introdução

Esta página explica alguns detalhes do funcionamento do siga-wf. Recomenda-se também consultar as seguintes fontes:

- [Manual Jbpm 3 (engine que serve de base para o Siga-Wf)](https://docs.jboss.org/jbpm/v3.2/userguide/html/)
- [Manual de procedimento do SIGA-WF](https://projeto-siga.googlecode.com/files/WFManualDeProcedimentoV2.doc)
- [Estudo de caso de aplicação de workflow](https://docs.google.com/file/d/0B3wJnNJHxdaiNFBHb1REWDBpX28)

# Documentação Técnica

- Para acessar a documentação técnica do Siga-Wf, [clique aqui](https://github.com/projeto-siga/siga/wiki/Siga-WF-Documenta%C3%A7%C3%A3o-T%C3%A9cnica)

# Utilização do Siga-Wf

## Elaborando fluxos

- A criação dos fluxos em uso no Siga-Doc foi feita por meio da [ferramenta GPD](http://docs.jboss.org/jbpm/v3/gpd/index.html), que é um plugin do JBPM para a IDE Eclipse e possibilita a geração gráfica do fluxo, gerando o arquivo XML necessário a partir do desenho.
- Após desenhado o fluxo, deve ser feito o deploy da definição do prcocesso para dentro do Siga-Wf. A ferramenta deve estar configurada para fazer deploy apontando para a URL .../sigawf/upload (o endereço completo dependerá da configuração do ambiente). o deploy guardará, na base de dados do Siga-Wf, a nova definição. 
- Um novo deploy de um fluxo não causa a alteração na execução dos processos do Siga-Wf já iniciados. Quando uma instância de um processo do Siga-Wf inicia, ela prossegue usando a mesma definição de processo até o seu fim. Apenas os fluxos iniciados a partir do momento em que a definição for alterada (ou seja, a partir do deploy) correrão sob a nova definição.

## Definindo os atendentes das tarefas do fluxo

- Após ter sido feito o deploy da definição do processo, acessa-se a opção Ferramentas -> Designar Tarefas para se definir o executor de cada tarefa. O atendente não necessariamente é uma lotação - pode ser um papel (por exemplo, o gestor do processo do Siga-Doc). Nesse caso, quando o processo do Siga-Doc for assinado e o processo do workflow for disparado, será verificado quem é o o gestor no Siga-Doc. Esse valor será então inserido na instância do processo do workflow. Assim, se, no fluxo, uma equipe é dona de uma tarefa, é porque foi usado esse recurso para defini-la como tal, seja diretamente ou por meio de um papel referenciado pelo fluxo. 
- Uma observação é que, se a definição da equipe atendente da tarefa não for feita, ocorrerá erro ao instanciar o processo do workflow (etapa que ocorre no momento da assinatura do processo no Siga-Doc). 
- Além da pré-definição da lotação atendente, quando uma pessoa acessa uma tarefa e clica em Prosseguir, ela é marcada como a responsável por aquela tarefa. Se o fluxo retornar àquele ponto, a pessoa já será automaticamente aceita pelo Siga-Wf como a atendente. 

## É possível estabelecer os atendentes das tarefas diretamente na definição do processo?

- Seria possível fazer essa associação na própria definição do processo, mas isso o tornaria menos flexível, restrito a um ambiente organizacional específico. Então, não é recomendável fazer essa definição estática, mas sim pela interface do sistema, após ter sido feito o deploy da definição do processo.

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