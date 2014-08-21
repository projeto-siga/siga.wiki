# Procedimentos para migrar os projetos do para o JBoss EAP 5.x.

Esta página descreve os procedimentos necessários para migrar os projetos siga, sigacd, sigaex, sigawf e suas dependências para o servidor Red Hat JBoss EAP 5.x. A migração dos projetos para o JBoss EAP 5.x não implica necessariamente em mudanças no código fonte. Serão necessárias algumas alterações em arquivos de configuração dos projetos (basicamente nos descritores web.xml), e na passagem das configurações atuais do JBoss 4.x (.org) para o JBoss EAP 5.x

Instalação do servidor JBoss EAP 5.x
Para instalar o JBoss EAP 5.x, basta descompactar o arquivo jboss-eap-5.1.2.zip em um diretório de sua preferência.

Obs: No momento da criação desta página, a última versão estável disponível no site da Red Hat era a versão 5.1.2 distribuida em um arquivo .zip chamado jboss-eap-5.1.2.zip.

Este procedimento irá criar o diretório jboss-eap-5.1 com uma instalação do JBoss EAP 5.1.2.

De agora em diante, o diretório onde foi feita a instalação do JBoss (jboss-eap-5.1\jboss-as), será referenciada como $JBOSS_HOME.

Obs: A Red Hat disponibiliza na Internet um guia completo de instalação do JBoss EAP 5.x. Para ter acesso a toda a documentação do JBoss EAP 5.x acesse a página do produto.

Criação do profile siga
O JBoss EAP 5.x vem com 6 profiles já pré-configurados (all, default, minimal, production, standard e web) localizados em $JBOSS_HOME\server, e cada um deles tem sua característica específica.

É boa prática criar uma cópia do profile que você irá utilizar mantendo assim o profile original inalterado, podendo ter sua configuração original consultada em caso de problemas durante a customização do seu profile.

Por padrão é utilizado o profile default. Se quiséssemos rodar o siga em um ambiente clusterizado, o profile mais indicado seria o profile all.

Crie uma cópia do profile default com o nome siga.

Disponibilizando as Dependências do Siga no Servidor
Baixe as dependências necessárias clicando aqui e descompacte o conteúdo do arquivo na pasta JBOSS_HOME\server\siga\lib.

Obs: As dependências siga-ext.jar, siga-ext-busca-textual.jar e siga-ext-conv-html.jar são extensões do Siga. Para garantir que a versão utilizada é a mais recente, é altamente recomendado gerar estes jars a partir de seus respectivos projetos.

Datasources
Copiar o arquivo oracle-crip-ds.xml para dentro da pasta $JBOSS_HOME\server\siga\deploy

Copiar o arquivo jbpm-crip-ds.xml para dentro da pasta $JBOSS_HOME\server\siga\deploy

Obs: Para criptografar strings e configurar datasources com senhas criptografadas consulte a página Criptografando Senhas de Datasources no JBoss EAP 5.x.

Preparando o JBoss Developer Studio 4.1.x
Server Runtime Environment
No menu principal do JBoss Developer Studio, clique em Window > Preferences > Server > Runtime Environments. Na Janela que se abrirá clique no botão Add. Na nova janela que se abrirá espanda os itens da pasta JBoss Enterprise Middleware e selecione o tipo JBoss Enterprise Application Platform 5.x Runtime, em seguida clique em Next. Na próxima Janela, clique em Browse e aponte para o diretório que contém a instalação do JBoss ($JBOSS_HOME). Em seguida, defina o JRE como Default JRE for JavaSE-1.6 ou outro JRE 6 de sua preferência. No último ítem configurável, selecione o Profile siga (criado anteriormente como cópia do profile default).

Obs: Se você não conseguir visualizar o profile siga listado junto com os outros profiles do JBoss (all, default, minimal, production, standard e web), verifique os passos executado para a instalação do JBoss (Instalação do vidor JBoss EAP 5.x).

Iniciando as Migrações