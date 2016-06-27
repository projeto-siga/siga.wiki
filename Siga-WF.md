
# Siga-Wf

[Siga](https://github.com/projeto-siga/siga/wiki/Siga) &rarr; Siga-Wf
## Introdução

O Siga-Wf é um módulo do Siga que usa a ferramenta [JBMP 3](https://docs.jboss.org/jbpm/v3.2/userguide/html/) para orquestrar a execução de tarefas. Essas tarefas são alocadas para pessoas e lotações conforme um mapa de tarefas, representando um fluxo predefinido, sendo cada tarefa designada a uma pessoa ou lotação. Na página inicial, são exibidas as tarefas alocadas para a pessoa ou lotação que está utilizando o sistema.

O Siga-Wf independe do módulo que o utiliza. Por exemplo, um documento do Siga-Doc pode estar associado a um processo do Siga-Wf. Ambos os módulos podem ser configurados de modo que um movimento no documento dispare uma ação no workflow, e vice-versa. Vários exemplos práticos dados nesta página se referem à integração entre o Siga-Doc e o Siga-Wf, mas poderiam também aludir à associação do workflow com outros módulos.

Recomenda-se também consultar as seguintes fontes:

- [Manual de procedimento do SIGA-WF](https://projeto-siga.googlecode.com/files/WFManualDeProcedimentoV2.doc)
- [Estudo de caso de aplicação de workflow](https://docs.google.com/file/d/0B3wJnNJHxdaiNFBHb1REWDBpX28)

## Documentação Técnica

- Para acessar a documentação técnica do Siga-Wf, [clique aqui](https://github.com/projeto-siga/siga/wiki/Siga-WF-Documenta%C3%A7%C3%A3o-T%C3%A9cnica)

## Funcionalidades do Siga-Wf

### Elaboração de fluxos

- A criação dos fluxos em uso no Siga-Doc foi feita por meio da [ferramenta GPD](http://docs.jboss.org/jbpm/v3/gpd/index.html), que é um plugin do JBPM para a IDE Eclipse e possibilita a geração gráfica do fluxo, gerando o arquivo XML necessário a partir do desenho.
- Após desenhado o fluxo, deve ser feito o deploy da definição do prcocesso para dentro do Siga-Wf. A ferramenta deve estar configurada para fazer deploy apontando para a URL .../sigawf/upload (o endereço completo dependerá da configuração do ambiente). O deploy guardará, na base de dados do Siga-Wf, a nova definição. 
- Um novo deploy de um fluxo não causa a alteração na execução dos processos do Siga-Wf já iniciados. Quando uma instância de um processo do Siga-Wf inicia, ela prossegue usando a mesma definição de processo até o seu fim. Apenas os fluxos iniciados a partir do momento em que a definição for alterada (ou seja, a partir do deploy) correrão sob a nova definição.

### Definição dos atendentes das tarefas do fluxo

- Após ter sido feito o deploy da definição do processo, é necessário acessar a opção Ferramentas -> Designar Tarefas para definir o executor de cada tarefa. Seria possível fazer essa associação na própria definição do processo (etapa anterior), mas isso o tornaria menos flexível, restrito a um ambiente organizacional específico. Então, não é recomendável fazer essa definição estática, mas sim pela interface do sistema, após ter sido feito o deploy da definição do processo.
- O atendente não necessariamente é uma lotação - pode ser um papel (por exemplo, o gestor do processo do Siga-Doc). Nesse caso, quando o processo do Siga-Doc for assinado e o processo do workflow for disparado, será verificado quem é o o gestor no Siga-Doc. Esse valor será então inserido na instância do processo do workflow. Assim, se, no fluxo, uma equipe é dona de uma tarefa, é porque foi usado esse recurso para defini-la como tal, seja diretamente ou por meio de um papel referenciado pelo fluxo. 
- Obs.: se a definição da equipe atendente da tarefa não for feita, ocorrerá erro ao instanciar o processo do workflow (etapa que ocorre no momento da assinatura do processo no Siga-Doc). 

### Iniciação do processo do Siga-Wf

- Um processo do Siga-Wf é iniciado sob demanda de um dos módulos do Siga. No caso do Siga-Doc, normalmente um processo do Siga-Wf é disparado quando um documento de um determinado modelo é assinado. 
- Alguns modelos tem o uso opcional do workflow. Nesses casos, a assinatura não dispara a geração do processo no Siga-Wf, mas é possível iniciar um processo do Siga-Wf em separado, independente de documento do Siga-Doc, por meio da opção Procedimentos -> Iniciar. Ao usar esse recurso, será necessário, na primeira tarefa do processo do Siga-Wf, informar o número do processo do Siga-Doc ao qual essa instância do workflow ficará associada. 
- Não faria sentido associar um processo físico do Siga-Doc a um processo do Siga-Wf, visto que o uso do workflow implica transferência automática de documentos, o que não se adequa à realidade física.

### Execução de tarefas

- A página inicial lista as tarefas designadas para a pessoa ou lotação. Clicar numa dessas tarefas levará à página de execução da tarefa, em que pode ser observado o fluxo completo e a posição atual, à direita. Essa tela também pode ser acessada a partir da tarja do workflow que aparece dentro de um documento associado a um processo do Siga-Wf. 
- Uma tarefa pode estar designada para uma lotação ou para uma pessoa. (Se o atendente definido no fluxo for um perfil do Siga-Doc, a tarefa já terá, nesse momento, sido atribuída à pessoa ou lotação associada ao documento por meio desse perfil). Estando designada para uma lotação, a tarja do workflow dentro do documento do Siga-Doc correspondente exibirá a informação "Aguardando Andamento". Esse estado, portanto, tem um significado diferente da situação "Aguardando Andamento" do Siga-Doc. Quando a tarefa é designada para uma pessoa, a tarja passa a indicar que ela é a designada para atender.
- Para dar andamento a uma tarefa, basta acessar a tela de exibição da tarefa (mencionada acima) e clicar em "Prosseguir". Se a tarefa possuir duas saídas, haverá um botão para cada saída definida.
- É possível, a uma pessoa, dar andamento numa tarefa cujo atendente é outra pessoa, desde que esta seja da mesma lotação. 

### Redesignação de tarefas específicas

- Qualquer pessoa de uma equipe designada para atender a uma tarefa pode direcionar a tarefa para outra equipe. Inicialmente, essa designação podia ser feita apenas na vertical, ou seja, apenas para lotações acima ou abaixo na hierarquia. A partir de uma certa versão, essa restrição foi eliminada, de modo que é possível designar uma tarefa para qualquer lotação. isso pode ser feito na tela que exibe a tarefa (exibida clicando-se sobre a tarefa na página inicial ou na tarja da parte superior da tela de exibição de um processo do Siga-Doc).