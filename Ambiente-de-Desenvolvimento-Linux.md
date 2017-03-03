As informações aqui apresentadas foram baseadas no documento Ambiente de desenvolvimento Siga DOC, da Justiça Federal do Rio de Janeiro (JFRJ), elaborado pelo Sr. Rodrigo Ramalho da Silva, em 11 de novembro de 2014, versão 1.0. Seu propósito é orientar a configuração do ambiente de desenvolvimento do projeto SIGA, em sistemas operacionais Linux - Ubuntu Xenial Xerus 64-bits.

## Convenções Adotadas

As orientações prestadas seguem a seguinte convenções tipográfica, para facilitar o entendimento das mesmas:

* **Fonte negrita** - usada para identificar palavras ou frases presentes em um sistema ou em uma documentação, tais como: nome da aplicação, títulos e subtítulos de menus e de seções, legendas dos campos de entrada e de imagens.
* `Fonte mono espaçada` - usada para destacar valores de entrada, linhas de comando, nomes de arquivos e diretórios (caminhos) e teclas individuais ou combinadas.
* _Fonte itálica_ - usada para denotar um texto em idioma estrangeiro ou que deve ser substituído por um valor adequado.

Outra convenção adotada, não tipográfica, corresponde ao nome do usuário do sistema operacional. Neste documento, o nome do usuário é `desenvolvedor`; então, substitua o mesmo pelo respectivo nome de usuário do sistema operacional, onde for pertinente.

Finalmente, as etapas que terminam em comandos a serem executados, identificados pela `fonte mono espaçada`, não apresentam pontuação.

# Sumário

1. [Informações Gerais](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#informa%C3%A7%C3%B5es-gerais)
 1. [Objetivo](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#objetivo)
 1. [Introdução](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#introdu%C3%A7%C3%A3o)
1. [Java Development Kit](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#java-development-kit)
 1. [Instalação](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#instala%C3%A7%C3%A3o)
 1. [Configuração](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#configura%C3%A7%C3%A3o)
 1. [Teste da Instalação e Configuração](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#teste-da-instala%C3%A7%C3%A3o-e-configura%C3%A7%C3%A3o)
1. [Apache Maven](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#apache-maven)
 1. [Instalação](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#instala%C3%A7%C3%A3o-1)
 1. [Configuração](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#configura%C3%A7%C3%A3o-1)
 1. [Teste da Instalação e Configuração](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#teste-da-instala%C3%A7%C3%A3o-e-configura%C3%A7%C3%A3o-1)
1. [Instalação do Git](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#instala%C3%A7%C3%A3o-do-git)
1. [Instalação do JBoss EAP](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#instala%C3%A7%C3%A3o-do-jboss-eap)
1. [Eclipse Luna IDE](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#eclipse-luna-ide)
  1. [Instalação](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#instala%C3%A7%C3%A3o-2)
  1. [Configuração](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#configura%C3%A7%C3%A3o-2)
    1. [Configuração do JDK no Eclipse](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#configura%C3%A7%C3%A3o-do-jdk-no-eclipse)
    1. [Configuração do JBoss EAP no Eclipse](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#configura%C3%A7%C3%A3o-do-jboss-eap-no-eclipse)
    1. [Configuração do Apache Maven no Eclipse](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#configura%C3%A7%C3%A3o-do-apache-maven-no-eclipse)
1. [Instalação e Configuração do SIGA](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#instala%C3%A7%C3%A3o-e-configura%C3%A7%C3%A3o-do-siga)
  1. [Instalação do Repositório do SIGA](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#instala%C3%A7%C3%A3o-do-reposit%C3%B3rio-do-siga)
  1. [Configuração do Repositório do SIGA no Eclipse](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#configura%C3%A7%C3%A3o-do-reposit%C3%B3rio-do-siga-no-eclipse)
  1. [Importação e Configuração do SIGA no Eclipse](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#importa%C3%A7%C3%A3o-e-configura%C3%A7%C3%A3o-do-siga-no-eclipse)
1. [Instalação do Navegador Web](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#instala%C3%A7%C3%A3o-do-navegador-web)
1. [Conclusão](https://github.com/projeto-siga/siga/wiki/Ambiente-de-Desenvolvimento-Linux#conclus%C3%A3o)

# Informações Gerais

## Objetivo

O documento atual tem por objetivos reunir e divulgar as orientações necessárias para a configuração do ambiente de desenvolvimento local do projeto SIGA. Assim, como resultado, espera-se a adesão de cada vez mais contribuintes para o aprimoramento do projeto.

## Introdução

O SIGA é um projeto open-source desenvolvido pelo Tribunal Regional Federal da 2ª Região (TRF2) e consiste num conjunto de módulos para gestão de diversas atividades administrativas:

* SIGA-DOC - módulo de gestão dos documentos;
* SIGA-WF - módulo de gestão de fluxos de trabalho;
* SIGA-SR - _informação pendente sobre a finalidade deste módulo_;
* SIGA-GC - _informação pendente sobre a finalidade deste módulo_;
* SIGA-IDP - módulo de identificação do pessoal;
* SIGA-GI - _informação pendente sobre a finalidade deste módulo_.

O projeto é desenvolvido em uma robusta plataforma de software, Java EE, que conta com os recursos de diversas interfaces de programação de aplicação (em inglês, _Application Programming Interfaces_ - API), contribuindo para a construção de softwares mais estáveis. A construção da aplicação utiliza a versão 7 do kit de desenvolvimento do Java (_Java Development Kit_ - JDK), detalhado adiante.

A configuração do ambiente de desenvolvimento tem como pré requisito, por motivo de comodidade, a instalação local do ambiente Docker do Projeto SIGA. As orientações para instalar o Docker e as imagens pertinentes estão disponíveis na página do Projeto SIGA, no GitHub. Assim, para instalar o ambiente Docker do Projeto SIGA, execute os procedimentos constantes no seguinte endereço: [https://github.com/projeto-siga/docker](https://github.com/projeto-siga/docker).

# Java Development Kit

## Instalação

O JDK 7 a ser instalado deve corresponder à distribuição fornecida pela Oracle, o Java HotSpot(TM) 64-Bit Server VM (build 24.71-b01, mixed mode), versão 1.7.0_71. O pacote de instalação pode ser baixado do site da fornecedora ou, por conveniência, do Google Drive. Então, execute um dos seguintes procedimentos:

* para _download_ a partir do site da Oracle, acesse: [http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html](http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html)
* para _download_ a partir do Google Drive, acesse: [https://drive.google.com/drive/u/2/folders/0B_WTuFAmL6ZER0JJcUJGWDFwa0E](https://drive.google.com/drive/u/2/folders/0B_WTuFAmL6ZER0JJcUJGWDFwa0E)

A instalação do Java, em sistemas operacionais Linux, pode ser realizada de diversas formas. A abordagem utilizada consiste na conversão do pacote instalador RPM em um do tipo DEB - formato de arquivos instaladores das distribuições Linux baseadas no Debian. Após a conversão, bastará executar o arquivo instalador. Então, execute, como super usuário, os seguintes procedimentos:

1. No **Terminal**, execute: `apt install alien`
1. Em seguida, execute: `alien --to-deb --script jdk-7u71-linux-x64.rpm`
1. Então, execute: `dpkg --install jdk_1.7.071-1_amd64.deb`

## Configuração

A variável de ambiente do Java, `JAVA_HOME`, deve ser configurada e seu diretório de arquivos binários deve constar no _classpath_ do sistema operacional. Tal configuração, em sistemas operacionais Linux, pode ser realizada de diversas formas. A abordagem utilizada consiste na criação de um arquivo no diretório `profile.d`. Então, execute, como super usuário, os seguintes procedimentos:

1. No **Terminal**, execute: `gedit /etc/profile.d/java.sh`
1. No editor de texto, **gedit**, insira as seguintes informações:
  * `JAVA_HOME=/usr/java/jdk1.7.0_71`
  * `export JAVA_HOME`
  * `export PATH=$PATH:$JAVA_HOME/bin`
1. Salve as alterações feitas no arquivo e feche o editor de texto;
1. No **Terminal**, execute: `source /etc/profile`

## Teste da Instalação e Configuração

O teste é um procedimento simples, que consiste na execução do Java. Assim, para verificar o sucesso da instalação e da configuração do Java, execute o seguinte procedimento:

* No **Terminal**, execute: `java -version`

# Apache Maven

## Instalação

A instalação do Apache Maven é um procedimento simples, basta descompactar o arquivo ZIP ou TAR.GZ. A versão a ser instalada deve corresponder a 3.2.1. O pacote de instalação pode ser baixado do _site_ do fornecedor ou, por conveniência, do Google Drive. Então, execute um dos seguintes procedimentos:

* para download a partir do site da Apache, acesse: [https://archive.apache.org/dist/maven/maven-3/3.2.1/binaries/](https://archive.apache.org/dist/maven/maven-3/3.2.1/binaries/)
* para download a partir do Google Drive, acesse: [https://drive.google.com/drive/u/2/folders/0B_WTuFAmL6ZEVnY5MThoRnR3cms](https://drive.google.com/drive/u/2/folders/0B_WTuFAmL6ZEVnY5MThoRnR3cms)

A abordagem utilizada para instalar o Apache Maven, em sistemas operacionais Linux, consiste na execução, como super usuário, dos seguintes procedimentos:

* No **Terminal**, execute: `mkdir -p /opt/apache/maven`
* Em seguida, execute: `unzip apache-maven-3.2.1.zip -d /opt/apache/maven`

## Configuração

A configuração do Apache Maven corresponde à criação das variáveis de sistema `M2_HOME` e `M2`, sendo a última adicionada ao valor da variável `PATH`. Os procedimentos de configuração são semelhantes aqueles mencionados acima, para configurar o Java. A abordagem utilizada consiste na criação de um arquivo no diretório `profile.d`. Então, execute, como super usuário, os seguintes procedimentos:

1. No **Terminal**, execute: `gedit /etc/profile.d/maven.sh`
1. No editor de texto, **gedit**, insira as seguintes informações:
  * `M2_HOME=/opt/apache/maven/apache-maven-3.2.1`
  * `export M2_HOME`
  * `M2=$M2_HOME/bin`
  * `export PATH=$PATH:$M2`
1. Salve as alterações feitas no arquivo e feche o editor de texto;
1. Execute: `chmod +x /opt/apache/maven/apache-maven-3.2.1/bin/*`
1. No **Terminal**, execute: `source /etc/profile`

## Teste da Instalação e Configuração

O teste é um procedimento simples, que consiste na execução do Apache Maven. Assim, para verificar o sucesso da instalação e da configuração do **Apache Maven**, execute o seguinte procedimento:

* No **Terminal**, execute: `mvn -v`

# Instalação do Git

A instalação do git, em sistemas operacionais Linux, é um procedimento simples. O repositório de pacotes das principais distribuições Linux possuem o instalador do git disponível. Então, execute, como super usuário, o seguinte procedimento:

* No **Terminal**, execute: `apt install git`
* Quando solicitado, confirme o download e a instalação; digite: `S`
* Então, tecle **Enter**.

# Instalação do JBoss EAP

A instalação do _JBoss Enterprise Application Platform_ (JBoss EAP) é um procedimento facilitado pela disponibilização, no _Google Drive_, do respectivo pacote de software configurado. Assim, após realizar o download, basta descompactar o arquivo ZIP e configurar os módulos do projeto SIGA, também disponibilizados no _Google Drive_. Então, execute, como super usuário, os seguintes procedimentos:

1. para _download_ do JBoss EAP, acesse: [https://drive.google.com/drive/u/2/folders/0B_WTuFAmL6ZEVnY5MThoRnR3cms](https://drive.google.com/drive/u/2/folders/0B_WTuFAmL6ZEVnY5MThoRnR3cms)
1. para _download_ dos módulos do projeto SIGA, acesse: [https://drive.google.com/drive/u/2/folders/0B_WTuFAmL6ZESjNFclNIVllrVzg](https://drive.google.com/drive/u/2/folders/0B_WTuFAmL6ZESjNFclNIVllrVzg)
1. No **Terminal**, execute: `mkdir /opt/jboss`
1. Em seguida, execute: `unzip jboss-eap-6.2.3.zip -d /opt/jboss`
1. Remova as aplicações antigas; execute: `rm -rf /opt/jboss/jboss-eap-6.2.3/standalone/deployments/*`
1. Remova os arquivos temporários; execute: `rm -rf /opt/jboss/jboss-eap-6.2.3/tmp/*`
1. Remova os módulos antigos do SIGA; execute: `rm -rf /opt/jboss/jboss-eap-6.2.3/modules/siga*`
1. Instale os módulos do SIGA; execute: `tar -zxvf modulos-siga.tar.gz --directory /opt/jboss/jboss-eap-6.2.3/modules`
1. Adicione um usuário de administração do JBoss EAP; execute: `cd /opt/jboss/jboss-eap-6.2.3/bin`
1. Execute: `chmod +x *.sh`
1. Em seguida, execute: `sh add-user.sh`
1. Informe a opção correspondente ao tipo de usuário de gerenciamento; digite: `a`
1. Então, tecle **Enter**;
1. Informe o nome do usuário; digite: `jbosseap`
1. Então, tecle **Enter**;
1. Informe a senha; digite: `jboss-eap-6.2.3`
1. Então, tecle **Enter**;
1. Confirme a senha;
1. Opcionalmente, mantenha a seleção de grupos vazia e tecle **Enter**;
1. Confirme a adição do usuário **jbosseap** ao domínio **ManagementRealm**; digite: `sim`
1. Então, tecle **Enter**;
1. Opcionalmente, confirme a utilização do usuário para conectar diferentes instâncias de servidor; digite: `sim`
1. Então, tecle **Enter**;
1. Caso tenha optado por utilizar o usuário para conectar diferentes instâncias de servidor, salve em arquivo o valor gerado para a tag `<secret-value />`;
1. Então, execute: `chown -R desenvolvedor:desenvolvedor /opt/jboss/jboss-eap-6.2.3`

# Eclipse Luna IDE

## Instalação

O Eclipse Luna é o ambiente de desenvolvimento integrado (em inglês, _Integrated Development Environment_ - IDE) utilizado para obter, editar e submeter o código-fonte do projeto SIGA, para gerenciar o servidor JBoss EAP, para fazer a implantação da aplicação, etc. O procedimento de instalação do Eclipse compreende o _download_ do pacote de instalação _Eclipse IDE for Java EE Developers_, a extração dos arquivos e a configuração das permissões e do arquivo lançador do aplicativo. Então, execute, como super usuário, os seguintes procedimentos:

1. Baixe o arquivo instalador do Eclipse Luna; acesse: [http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/luna/SR2/eclipse-jee-luna-SR2-linux-gtk-x86_64.tar.gz](http://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/luna/SR2/eclipse-jee-luna-SR2-linux-gtk-x86_64.tar.gz)
1. No **Terminal**, execute: `mkdir /opt/eclipse`
1. Em seguida, execute: `tar -zxvf eclipse-jee-luna-SR2-linux-gtk-x86_64.tar.gz --directory /opt/eclipse`
1. Altere o nome do diretório; execute: `mv /opt/eclipse/eclipse /opt/eclipse/eclipse-jee-luna-SR2-linux-gtk-x86_64`
1. Crie um _link_ simbólico para o aplicativo; execute: `ln -s /opt/eclipse/eclipse-jee-luna-SR2-linux-gtk-x86_64/eclipse /opt/eclipse/eclipse-luna`
1. Em seguida, crie o arquivo lançador do aplicativo; execute: `gedit /usr/share/applications/eclipse-luna.desktop`
1. Insira o seguinte conteúdo no arquivo:
  * `[Desktop Entry]`
  * `Encoding=UTF-8`
  * `Name=Eclipse Luna IDE`
  * `Comment=Integrated Development Environment`
  * `Exec=/opt/eclipse/eclipse-luna %F`
  * `Icon=/opt/eclipse/eclipse-jee-luna-SR2-linux-gtk-x86_64/icon.xpm`
  * `NoDisplay=false`
  * `Terminal=false`
  * `Type=Application`
  * `Categories=Application;`
  * `MimeType=application/x-java;`
1. Edite as configurações de memória; execute: `gedit /opt/eclipse/eclipse-jee-luna-SR2-linux-gtk-x86_64/eclipse.ini`
1. Altere os valores conforme abaixo:
  * `org.eclipse.platform`
  * `--launcher.XXMaxPermSize`
  * `1042m`
  * `--launcher.defaultAction`
  * `openFile`
  * `--launcher.appendVmargs`
  * `-vmargs`
  * `-Dosgi.requiredJavaVersion=1.6`
  * `-XX:MaxPermSize=1024m`
  * `-Xms1024m`
  * `-Xmx2048m`
1. Então, execute: `chown -R desenvolvedor:desenvolvedor /opt/eclipse/eclipse-jee-luna-SR2-linux-gtk-x86_64`

## Configuração

A configuração do Eclipse Luna IDE compreende a instalação do adaptador de servidores de aplicação JBoss e a configuração do JDK padrão, do Apache Maven, do servidor JBoss EAP 6.2.3 e das informações da conta de usuário Git no Eclipse Luna. Então, execute os seguintes procedimentos:

1. Execute o Eclipse Luna IDE;
1. Selecione o diretório de workspace, por exemplo: `/home/desenvolvedor/workspace/luna`

### Configuração do JDK no Eclipse

1. Clique **Window > Preferences**;
1. No campo de pesquisa da tela **Preferences**, digite: `Installed JREs`
1. Clique na opção **Installed JREs**;
1. Clique no botão **Add…**;
1. Selecione **Standard VM**;
1. Clique no botão **Next**;
1. No campo **JRE home**, clique em **Directory**;
1. Selecione o diretório de instalação do Java, por exemplo: `/usr/java/jdk1.7.0_71`;
1. Clique no botão **OK**;
1. Então, clique no botão **Finish**;
1. Finalize a configuração do Java; clique no botão **OK**.

### Configuração do JBoss EAP no Eclipse

1. Clique na aba **Servers**;
1. Clique no _link_ **No servers available. Click this link to create a new server…**;
1. Clique no _link_ **Download additional server adapters**;
1. Na tela **Install New Extension**, selecione a opção **JBossAS Tools**;
1. Clique no botão **Next**;
1. Selecione a opção **I accept the terms of the license agreement**;
1. Então, clique no botão **Finish**;
1. Na janela de diálogo **Install Extension**, clique no botão **OK**;
1. Na janela de diálogo **Security Warning**, clique no botão **OK**;
1. Na janela de diálogo **Software Updates**, clique no botão **Yes**;
1. Após reinicialização do Eclipse, execute novamente a etapa **2**;
1. Em **Select the server type**, selecione: **JBoss Enterprise Application Platform 6.1+**;
1. No campo **Server name**, digite: **JBoss EAP 6.2.3**;
1. Clique no botão **Next**;
1. Novamente, clique no botão **Next**;
1. No campo **Name** da tela **JBoss Runtime**, digite: `JBoss EAP 6.2.3 Runtime`
1. Em seguida, clique no botão **Browse…**;
1. Selecione o diretório de instalação do JBoss EAP, por exemplo: `/opt/jboss/jboss-eap-6.2.3`
1. Na seção **Runtime JRE**, selecione a opção **Alternate JRE**;
1. Então, selecione a opção **jdk1.7.0_71**;
1. Então, clique no botão **Finish**.
1. Ainda na aba **Servers**, expanda o conteúdo de **JBoss EAP 6.2.3 > Filesets > Configuration File ${jboss_config_dir}**;
1. Abra o arquivo de configuração do JBoss EAP; execute um clique duplo sobre **standalone.xml**;
1. No editor de arquivos XML, clique na aba **Source**;
1. Execute a ferramenta de pesquisa, teclando **Ctrl + F**;
1. No campo **Find** da tela **Find/Replace**, digite: `jdbc:oracle:thin:@//mclaren:1521/DESENV`
1. No campo **Replace with** da mesma tela, digite: `jdbc:oracle:thin:@//192.168.99.100:49161/xe`
1. Então, clique no botão **Replace All**.
1. Localize a configuração do _datasource_ **SigaGcDS**;
1. Altere o conteúdo da tag `<security>`, da seguinte forma:
  * `<security>`
  * `<user-name>sigagc</user-name>`
  * `<password>sigagc</password>`
  * `</security>`
1. Após o _datasource_ **SigaGcDS**, configure o _datasource_ **SigaPpDS**; digite:
  * `<datasource jta="false" jndi-name="java:/jboss/datasources/SigaPpDS" pool-name="SigaPpDS" enabled="true" use-ccm="false">`
  * `<connection-url>jdbc:oracle:thin:@//192.168.99.100:49161/xe</connection-url>`
  * `<driver-class>oracle.jdbc.OracleDriver</driver-class>`
  * `<driver>ojdbc6.jar</driver>`
  * `<security>`
  * `<user-name>sigapmp</user-name>`
  * `<password>sigapmp</password>`
  * `</security>`
  * `<validation>`
  * `<validate-on-match>false</validate-on-match>`
  * `<background-validation>false</background-validation>`
  * `</validation>`
  * `<statement>`
  * `<share-prepared-statements>false</share-prepared-statements>`
  * `</statement>`
  * `</datasource>`
1. Finalmente, salve e feche o arquivo **standalone.xml**.
1. Na aba **Servers**, selecione o **JBoss EAP 6.2.3**;
1. Então, clique no botão **Start the server**;
1. No navegador, acesse: [http://localhost:9990](http://localhost:9990)
1. Informe as credenciais de acesso cadastradas na instalação do JBoss EAP 6.2.3;
1. No **Console de Gerenciamento do JBoss EAP**, clique no menu **Profile**;
1. Na seção **General Configuration**, clique na opção **System Properties**;
1. Na tela **System Properties**, clique no botão **Add**;
1. Na janela **Create System Property**, no campo **Name**, digite: `siga.properties.file`
1. Na mesma janela, no campo **Value**, digite: `${jboss.server.base.dir}/properties/siga.properties`
1. Então, clique no botão **Save**;
1. Finalmente, reinicie o servidor JBoss EAP 6.2.3.

### Configuração do Apache Maven no Eclipse

1. Clique **Window > Preferences**;
1. No campo de pesquisa da tela **Preferences**, digite: `Maven`
1. Clique na opção **Installations**;
1. Clique no botão **Add…**;
1. Na janela **New Maven Runtime**, para a opção **Installation type**, selecione **External**;
1. Clique no botão **Directory…**;
1. Selecione o diretório de instalação do **Apache Maven**, por exemplo: `/opt/apache/maven/apache-maven-3.2.1`
1. Clique no botão **Finish**;
1. Em **Select the installation used to launch Maven**, selecione **apache-maven-3.2.1**;
1. Clique no botão **OK**.

# Instalação e Configuração do SIGA

A instalação do SIGA corresponde ao download e à importação do código-fonte, como um projeto Maven, no Eclipse Luna IDE.

## Instalação do Repositório do SIGA

A instalação do repositório do SIGA, por comodidade, corresponde à extração do conteúdo do arquivo **m2.zip** e ao _download_ do código-fonte do projeto. Então, execute os seguintes procedimentos:

1. No **Terminal**, execute: `unzip m2.zip -d /home/desenvolvedor`
1. Em seguida, execute: `cd /home/desenvolvedor/workspace/luna`
1. Então, execute: `git clone -b master https://github.com/projeto-siga/siga.git`
1. Renomeie o diretório; execute: `mv siga siga-doc`
1. Acesse o diretório do projeto; execute: `cd siga-doc`
1. Finalmente, execute: `mvn clean install -Dmaven.test.skip=true -Dsiga.versao=1.1.1`

## Configuração do Repositório do SIGA no Eclipse

1. Clique **Window > Preferences**;
1. No campo de pesquisa da tela **Preferences**, digite: `Git`
1. Clique na opção **Configuration**;
1. Na tela **Configuration**, clique no botão **Add Entry…**;
1. No campo **Key** da janela de diálogo **Add a configuration entry**, digite: `user.name`
1. No campo **Value** da mesma janela, digite o nome cadastrado na conta Git;
1. Clique no botão **OK**;
1. Novamente, clique no botão **Add Entry…**;
1. No campo **Key** da janela de diálogo **Add a configuration entry**, digite: `user.email`
1. No campo **Value** da mesma janela, digite o e-mail cadastrado na conta Git;
1. Clique no botão **OK**;
1. Na tela **Configuration**, clique no botão **OK**.
1. Clique no botão **Open Perspective**;
1. Na janela **Open Perspective**, selecione a opção **Git**;
1. Clique no botão **OK**;
1. Na aba **Git Repositories**, clique no _link_ **Add an existing local Git repository**;
1. Na janela **Add Git Repositories**, clique no botão **Browse…**;
1. Em seguida, selecione: `/home/desenvolvedor/workspace/luna/siga-doc`
1. Finalmente, clique no botão **Finish**.

## Importação e Configuração do SIGA no Eclipse

1. No Eclipse Luna IDE, clique no botão **Open Perspective**;
1. Na janela **Open Perspective**, selecione a opção **Java EE (default)**;
1. Clique no botão **OK**;
1. Então, clique no menu **File**;
1. Em seguida, clique na opção **Import…**;
1. Na tela **Import**, no campo **Select an import source**, digite: `Existing Maven Projects`
1. Clique no botão **Next**;
1. Em seguida, clique no botão **Browse…**;
1. Então, selecione o diretório do projeto, onde o código-fonte foi baixado; por exemplo: `/home/desenvolvedor/workspace/luna/siga-doc`
1. Selecione todos os projetos;
1. Clique no botão **Finish**;
1. No Eclipse Luna IDE, abra o arquivo **pom.xml**, do projeto **siga-doc**;
1. No editor de arquivos POM, clique na aba **pom.xml**;
1. Localize o seguinte código:
  * `<plugin>`
  * `<groupId>org.apache.maven.plugins</groupId>`
  * `<artifactId>maven-enforcer-plugin</artifactId>`
  * `<version>1.3.1</version>`
  * `<executions>`
  * `<execution>`
  * `<id>enforce-property</id>`
  * `<goals>`
  * `<goal>enforce</goal>`
  * `</goals>`
  * `<configuration>`
  * `<rules>`
  * `<requireProperty>`
  * `<property>siga.versao</property>`
  * `<message>`
  * `${line.separator}`
  * `${line.separator}`
  * `DEFINA A PROPRIEDADE siga.versao !`
  * `${line.separator}`
  * `-Dsiga.versao=a.b.c.d`
  * `${line.separator}`
  * `${line.separator}`
  * `</message>`
  * `<regex>(develop|(release-|hotfix-)?\d{1,}\.\d{1,}\.\d{1,}(\.\d{1,})?)(-alfa|-beta|-teste)?(-\d.*)?</regex>`
  * `<regexMessage>`
  * `${line.separator}`
  * `${line.separator}`
  * `FORMATO INVALIDO DO PARAMETRO siga.versao.`
  * `${line.separator}`
  * `Exemplos: 3.10.0, 3.11.1.5, release-1.0.0, hotfix-1.2.3.4, develop,`
  * `4.5.0-beta`
  * `${line.separator}`
  * `${line.separator}`
  * `</regexMessage>`
  * `</requireProperty>`
  * `</rules>`
  * `<fail>true</fail>`
  * `</configuration>`
  * `</execution>`
  * `</executions>`
  * `</plugin>`
1. Substitua o código localizado na etapa anterior pelo seguinte:
  * `<plugin>`
  * `<groupId>org.eclipse.m2e</groupId>`
  * `<artifactId>lifecycle-mapping</artifactId>`
  * `<version>1.0.0</version>`
  * `<configuration>`
  * `<lifecycleMappingMetadata>`
  * `<pluginExecutions>`
  * `<pluginExecution>`
  * `<pluginExecutionFilter>`
  * `<groupId>org.apache.maven.plugins</groupId>`
  * `<artifactId>maven-enforcer-plugin</artifactId>`
  * `<versionRange>[1.0.0,)</versionRange>`
  * `<goals>`
  * `<goal>enforce</goal>`
  * `</goals>`
  * `<configuration>`
  * `<rules>`
  * `<requireProperty>`
  * `<property>siga.versao</property>`
  * `<message>`
  * `${line.separator}`
  * `${line.separator}`
  * `DEFINA A PROPRIEDADE siga.versao !`
  * `${line.separator}`
  * `-Dsiga.versao=a.b.c.d`
  * `${line.separator}`
  * `${line.separator}`
  * `</message>`
  * `<regex>(develop|(release-|hotfix-)?\d{1,}\.\d{1,}\.\d{1,}(\.\d{1,})?)(-alfa|-beta|-teste)?(-\d.*)?</regex>`
  * `<regexMessage>`
  * `${line.separator}`
  * `${line.separator}`
  * `FORMATO INVALIDO DO PARAMETRO siga.versao.`
  * `${line.separator}`
  * `Exemplos: 3.10.0, 3.11.1.5, release-1.0.0, hotfix-1.2.3.4, develop, 4.5.0-beta`										
  * `${line.separator}`
  * `${line.separator}`
  * `</regexMessage>`
  * `</requireProperty>`
  * `</rules>`
  * `<fail>true</fail>`
  * `</configuration>`
  * `</pluginExecutionFilter>`
  * `<action>`
  * `<ignore />`
  * `</action>`
  * `</pluginExecution>`
  * `</pluginExecutions>`
  * `</lifecycleMappingMetadata>`
  * `</configuration>`
  * `</plugin>`
1. No Eclipse Luna IDE, clique no menu **Window**;
1. Então, clique em **Preferences**;
1. Na janela **Preferences**, digite: `Validation`
1. Clique na opção **Web > HTML Files > Validation**;
1. Na janela **Validation**, expanda o conteúdo de **Attributes**;
1. Altere o valor de **Attribute value using wrong case character**, selecionando: **Warning**;
1. Clique no botão **OK**;
1. Caso seja exibida a janela **Validation Settings Changed**, clique no botão **Sim**;
1. No Eclipse Luna IDE, na aba **Project Explorer**, selecione o projeto **sigagc**;
1. Então, acesse o menu de contexto do projeto, clicando com o botão direito do _mouse_;
1. Em seguida, clique em **Properties**;
1. No campo de pesquisa da tela **Properties for sigagc**, digite: `Validation`
1. Clique na opção **Validation**;
1. Na tela **Validation**, selecione a opção **Enable project specific settings**;
1. Em **The selected validators will run when the validation is performed**, nas colunas **Manual** e **Build**, desmarque a opção **JPA Validator**;
1. Então, clique no botão **OK**;
1. Repita os procedimentos das etapas **16** a **23**, para o projeto **sigasr**;
1. Repita os procedimentos das etapas **16** a **18**, para o projeto **siga**;
1. No campo de pesquisa da tela **Properties for siga**, digite: `JavaScript`
1. Clique na opção **Include Path**;
1. Na tela **Include Path**, selecione a aba **Source**;
1. Em **Source files and folders in the Global Scope**, expanda o conteúdo de **siga/src/main/webapp**;
1. Então, selecione a opção **Excluded: (None)**;
1. Clique no botão **Edit…**;
1. Na janela **Inclusion and Exclusion Patterns**, em **Exclusion patterns**, clique no botão **Add…**;
1. Na janela **Add Exclusion Pattern**, clique no botão **Browse…**;
1. Na janela **Exclusion Pattern Selection**, selecione **javascript/****;
1. Novamente na janela **Add Exclusion Pattern**, clique no botão **OK**;
1. Então, na janela **Inclusion and Exclusion Patterns**, clique no botão **Finish**;
1. Novamente, na janela **Properties for siga**, digite: `Validation`
1. Clique na opção **Validation**;
1. Na tela **Validation**, selecione a opção **Enable project specific settings**;
1. Em **The selected validators will run when the validation is performed**, nas coluna **Manual** e **Build**, desmarque as seguintes opções:
  * **JSF Application Configuration Validator**;
  * **JSP Content Validator**;
  * **JSP Syntax Validator**.
1. Clique no botão **OK**;
1. Repita os procedimentos das etapas **33**, **45** a **48**, para os projetos **siga-vraptor-module**, **sigaex** e **sigagc**;
1. Repita os procedimentos das etapas **33** a **41**, para o projeto **sigagc**;
1. Na janela **Exclusion Pattern Selection**, selecione **public/javascripts/plupload**;
1. No Eclipse Luna IDE, abra o arquivo **results-xunit.xml**, do diretório **configuracao/Play/codigo-fonte/play-siga-1.3.x/play1/modules/testrunner/app/views/TestRunner**, do projeto **siga-doc**;
1. No editor de arquivos XML, clique na aba **Source**;
1. Na primeira linha, onde consta o código `<?xml version="1.0" encoding="UTF-8"?>`, remova o caractere não imprimível que acarreta o erro de validação; selecione desde o caractere **>** (maior que), na primeira linha, até o caractere **<** (menor que), da tag de abertura `testesuite`;
1. Em seguida, para remover o conteúdo selecionado, tecle **Delete**;
1. Então, digite o caractere **>** (maior que), na primeira linha, no mesmo lugar do anterior;
1. Encerrando a edição deste arquivo, digite o caractere **<** (menor que), na tag de abertura `testesuite`, no mesmo lugar do anterior;
1. Opcionalmente, para formatar o conteúdo do arquivo, tecle **Ctrl + Shift + F**;
1. Salve as alterações e feche o editor;
1. No Eclipse Luna IDE, abra o arquivo **exemplo-roteiro.xml**, do diretório **src/test/br/gov/jfrj/xml/test/**, do diretório **siga-cp-sinc**;
1. No editor de arquivos XML, clique na aba **Source**;
1. Então, apague todas as ocorrências do caractere **-** (traço) antes das _tags_ de abertura;
1. Na primeira linha, onde consta o código `<?xml version="1.0" encoding="UTF-8"?>`, remova o caractere não imprimível que acarreta o erro de validação; selecione desde o caractere **>** (maior que), na primeira linha, até o caractere **<** (menor que), da tag de abertura `base`;
1. Em seguida, para remover o conteúdo selecionado, tecle **Delete**;
1. Então, digite o caractere **>** (maior que), na primeira linha, no mesmo lugar do anterior;
1. Encerrando a edição deste arquivo, digite o caractere **<** (menor que), na tag de abertura `base`, no mesmo lugar do anterior;
1. Opcionalmente, para formatar o conteúdo do arquivo, tecle **Ctrl + Shift + F**;
1. Salve as alterações e feche o editor;
1. Repita as etapas **61** a **64** e **69** para o arquivo **implanta.xml**;
1. Repita as etapas **61** e **62** e **64** a **69** para os arquivos **exemplo-roteiro.xml** e **implanta.xml**, ambos do diretório **siga-cp-sinc/src/test/br/gov/jfrj/xml/test**, do projeto **siga-doc**;
1. No Eclipse Luna IDE, abra os respectivos arquivos **pom.xml**, dos projetos **siga-ex-gsa** e **siga-cp-sinc**;
1. No editor de arquivos POM, clique na aba **pom.xml**;
1. Remova as marcações de comentário da seguinte dependência:
  * `<dependency>`
  * `<groupId>com.sun</groupId>`
  * `<artifactId>tools</artifactId>`
  * `<version>1.6.0</version>`
  * `<scope>system</scope>`
  * `<systemPath>/usr/java/jdk1.7.0_71/lib/tools.jar</systemPath>`
  * `</dependency>`
1. Inclua a seguinte dependência:
  * `<dependency>`
  * `<groupId>com.sun</groupId>`
  * `<artifactId>tools</artifactId>`
  * `<version>1.6.0</version>`
  * `<scope>system</scope>`
  * `<systemPath>/usr/java/jdk1.7.0_71/lib/tools.jar</systemPath>`
  * `</dependency>`

## Atualização do Módulo SIGA-EXT

1. No **Terminal**, execute: `cd /home/desenvolvedor/workspace/luna/siga-doc/siga-ext`
1. Em seguida, execute: `mvn clean compile package`
1. Então, execute: `cp target/siga-ext.jar /opt/jboss/jboss-eap-6.2.3/modules/sigadoc/ext/main/`
1. Na aba **Servers**, selecione o **JBoss EAP 6.2.3**;
1. Clique no botão **Restart the server**.

# Instalação do Navegador Web

O Projeto SIGA depende de uma extensão do projeto Chromium. Então, a presente seção orienta a instalação do respectivo navegador Web, que varia conforme o sistema operacional. Então, execute, como super usuário, os seguintes procedimentos:

1. No **Terminal**, execute: `apt install chromium-browser`
1. Quando solicitado, confirme o _download_ e a instalação; digite: `S`
1. Tecle **Enter**.

# Conclusão

A execução dos procedimentos apresentados neste documento possibilita a configuração do ambiente de desenvolvimento do projeto SIGA, em sistemas operacionais Linux. Assim, os interessados em contribuir com o projeto SIGA contarão com o ambiente necessário para o desenvolvimento de novas funcionalidades, para o aprimoramento do código-fonte e para a solução de eventuais problemas.