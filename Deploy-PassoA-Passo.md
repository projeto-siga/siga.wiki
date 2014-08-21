# Passos para fazer o deploy de cada módulo e verificar se estão funcionando corretamente.

# Introdução

Este documento explica como fazer o deploy passo a passo de modo que possa verificar qual módulo está apresentando problemas.


# Sequência de deploy

1. Faça undeploy dos projetos siga
1. siga.war
1. sigacd.war
1. sigaex.war
1. sigawf.war
1. Verifique se o jboss-console está funcionado (ou outro sistema qualquer que esteja rodando no Jboss)
1. Faça o deploy do siga.war
1. Acesse o endereço {{{http://<endereço_do_servidor>:<porta>/siga}}}
1. Verifique se a página de login do siga aparece
1. Tente fazer login com o usuário de teste
1. Se estiver tudo certo, aparecerá o menu do siga, porém com a parte central em branco
1. Acesse o endereço {{{http://<endereço_do_servidor>:<porta>/siga/servicos/GiService?wsdl}}} para testar o webservice
1. Faça o deploy do sigacd.war
1. Acesse o endereço {{{http://<endereço_do_servidor>:<porta>/sigacd/servicos/CdService?wsdl}}} para testar o webservice
1. Faça o deploy do sigaex.war
1. Acesse o endereço {{{http://<endereço_do_servidor>:<porta>/sigaex/expediente/doc/listar.action?primeiraVez=sim}}}
1. Verifique se aparece a tela de pesquisa de documentos
1. Acesse o endereço {{{http://<endereço_do_servidor>:<porta>/siga}}}
1. Verifique se aparecem os quadros de documentos na página inicial (lado esquerdo da página)
1. Acesse o endereço {{{http://<endereço_do_servidor>:<porta>/sigaex/servicos/ExService?wsdl}}} para testar o webservice
1. Faça o deploy do sigawf.war
1. Acesse o endereço {{{http://<endereço_do_servidor>:<porta>/sigawf/inbox.action}}}
1. Verifique a aparece o quadro de tarefas
1. Acesse o endereço {{{http://<endereço_do_servidor>:<porta>/siga}}}
1. Verifique se aparecem os quadros de tarefas na página inicial (lado direito da página)
1. Acesse o endereço {{{http://<endereço_do_servidor>:<porta>/sigawf/servicos/WfService?wsdl}}} para testar o webservice

 
 
Obs:
1. Durante o deploy, é interessante monitorar o log do servidor para que você possa visualizar possíveis erros
1. Os módulos siga e sigawf, quando carregando, normalmente exibem no log as classes mapeadas. Por exemplo: *INFO: Reading mappings from resource: br/gov/jfrj/siga/dp/DpLotacao.hbm.xml*
1. Uma outra tentativa que pode ser feita é remover qualquer outro sistema da pasta “deploy” (que não seja essencial para o Jboss) e fazer o teste apenas com os 4 módulos do siga.