# Explica como usar a máquina virtual para avaliação do SIGA

# Introdução

 Disponibilizamos uma [máquina virtual pré-configurada](https://drive.google.com/file/d/0B_WTuFAmL6ZEVTVjclRNUUFSRjQ/edit?usp=sharing:) para que o SIGA possa ser avaliado sem a necessidade de realização de todos os passos referentes a configuração e instalação. Esta página tem por objetivo explicar como utilizar a máquina virtual para avaliação do SIGA.

<h3><FONT color="red">ATENÇÃO: A máquina virtual de avaliação não foi testada em ambiente de produção. Portanto, utilize-a apenas para fins de testes.</FONT></h3>

# Procedimentos

- Faça o download da [máquina virtual para avaliação do SIGA](https://drive.google.com/file/d/0B_WTuFAmL6ZEVTVjclRNUUFSRjQ/edit?usp=sharing)
- Descompacte o arquivo baixado.
- Faça o download do [Oracle VirtualBox](https://www.virtualbox.org)
- Instale o [Oracle VirtualBox](https://www.virtualbox.org)
- Após instalado, abra o [Oracle VirtualBox](https://www.virtualbox.org)
- Clique no menu Máquina/Acrescentar...
- Localize o arquivo sigavm.vbox no diretório que você descompactou o arquivo baixado e clique no botão "Abrir"
- A máquina do SIGA aparecerá na lista de máquinas do [Oracle VirtualBox](https://www.virtualbox.org) como o nome "sigavm"
- Clique com o botão direito do mouse na máquina "sigavm"
- Clique em "iniciar"

# Informações da máquina virtual de avaliação do SIGA

    #Aplicativos instalados
    Sistema operacional: Linux Fedora 17
    Banco de dados: Oracle XE 11g
    Servidor de aplicações: JBoss 4.2.3 GA
    Controle de versões: Git 1.7.11.7
    Controle de versão do esquema do banco de dados: Flyway 1.7
    Versão do SIGA: 2.1.4
    
    #Rede
    Nome do host: sigavm
    Endereço de acesso ao SIGA: http://localhost:8080/siga
    
    #Usuários dos linux
    Superusuário: root
    Senha do superusuário: Password1
    
    Usuário comum: siga 
    Senha do usuário comum: siga
    
    #Dados do oracle
    Usuário:system Senha:siga
    Usuário:corporativo Senha:corporativo
    Usuário:siga Senha:siga
    Usuário:sigawf Senha:sigawf
    
    Instância do banco: xe
    
    #Usuário do SIGA
    Usuário: ZZ99999
    Senha: Password1
    

# Atualizar o banco de dados

Para atualizar o banco dados da máquina virtual, execute:

    cd /home/siga/repositorios/_git_google
    git fetch
    git checkout master
    git merge origin/master
    cd /home/siga/flyway
    ./flyway.sh -configFile=conf/flyway.corporativo.properties migrate
    ./flyway.sh -configFile=conf/flyway.siga.properties migrate
    ./flyway.sh -configFile=conf/flyway.sigawf.properties migrate

**OBS:** Se ao executar os comandos do git aparecer o erro "insufficient permission for adding an object to repository database", execute o comando abaixo e repita a operação:

    su
    [informe a senha do root]
    chown -R siga:siga .git/*
    exit

 

 
 