# Descreve os passos para fazer a instalação do SIGA

# Introdução

Este documento descreve os passos necessários para a instalação do SIGA. Se você deseja apenas ver o SIGA funcionando, experimente a [máquina virtual do SIGA](http://code.google.com/p/projeto-siga/wiki/SigaVM).

Para obter as versões já compiladas clique [aqui](https://drive.google.com/folderview?id=0B_WTuFAmL6ZEempvcjlWUjlHRU0)


# Instalando o SIGA

- Instale o JBOSS
- Coloque a seguinte policy no arquivo server/default/conf/login-config.xml do JBOSS
        <application-policy name = "SigaPolicy"> 
          <authentication>          
            <login-module code="org.jboss.security.auth.spi.DatabaseServerLoginModule" flag="required">            
              <module-option name="dsJndiName">java:/SigaCpDS</module-option>
              <module-option name="principalsQuery">                    
                       select SENHA_IDENTIDADE from CP_IDENTIDADE where LOGIN_IDENTIDADE=?  and ID_TP_IDENTIDADE = 1 and HIS_DT_FIM is null and DATA_CANCELAMENTO_IDENTIDADE is null                
              </module-option>                
              <module-option name="rolesQuery">                    
                       select 'sigausuario', 'Roles' from dual 
                       union select sigla_grupo, 'Roles' 
                       from cp_identidade i, dp_pessoa p, dp_pessoa ps, cp_grupo g, cp_configuracao c 
                       where i.login_identidade = ? and c.id_pessoa = ps.id_pessoa and i.id_pessoa = p.id_pessoa and ps.id_pessoa_inicial = p.id_pessoa_inicial and c.id_grupo = g.id_grupo
                       and c.dt_fim_vig_configuracao is null  and i.his_ativo = 1 and data_cancelamento_identidade is null and g.id_tp_grupo = 3 and c.id_tp_configuracao = 203
              </module-option> 
              <module-option name="hashAlgorithm">MD5</module-option>
              <module-option name="hashEncoding">rfc2617</module-option> 
            </login-module>       
          </authentication>    
        </application-policy>
- Configure os connectors (server/default/deploy/jboss-web.deployer/server.xml):

    <Connector port="8080" address="${jboss.bind.address}"    
             maxThreads="250" maxHttpHeaderSize="20097152" maxPostSize="20097152"
             emptySessionPath="true" protocol="HTTP/1.1"
             enableLookups="false" redirectPort="8443" acceptCount="100"
             connectionTimeout="20000" disableUploadTimeout="true" useBodyEncodingForURI="true" URIEncoding="UTF-8"/>

    <Connector port="8009" address="${jboss.bind.address}" 
    maxThreads="300" protocol="AJP/1.3"
             emptySessionPath="true" enableLookups="false" redirectPort="8443" useBodyEncodingForURI="true" URIEncoding="UTF-8"  maxHttpHeaderSize="20097152" maxPostSize="20097152"/>

- Defina o Single Sign On (server/default/deploy/jboss-web.deployer/server.xml):
    <Valve className="org.apache.catalina.authenticator.SingleSignOn" />


- Configure o BouncyCastle. Vide [este link](http://code.google.com/p/projeto-siga/wiki/BouncyCastle)
- Faça o checkout da versão mais atual
- Execute o procedimento [criar o banco de dados](CriandoBDSIGA)
- Exporte os projetos para o servidor de aplicação (server/default/deploy):

    siga.war
    sigaex.war
    sigacd.war
    sigawf.war

- Faça deploy do [ckeditor](http://code.google.com/p/projeto-siga/downloads/detail?name=ckeditor.war) em server/default/deploy

- Exporte o projeto para o diretório de bibliotecas  (server/default/lib)

    siga-ext.jar

- Configure o arquivo no diretório de configuração (server/default/conf) [mais informações](SigaProperties#)

    siga.properties 

- Ajustem o arqvo oracle-ds.xml

- Coloque os [arquivos do FOP](http://projeto-siga.googlecode.com/files/arquivos_fop.zip) no diretório %JBOSS_HOME%/server/default/conf/gerador_rtf.
- crie os links simbólicos para os arquivos
    ls -s %JBOSS_HOME%/server/default/conf/gerador_rtf/* %JBOSS_HOME%/bin 

- Inicie o servidor de aplicação

# Dados iniciais

- Usuario: ZZ99999
- Senha: Password1

# Considerações sobre JBoss 5.2 EAP

- Faça o download das seguintes [blibliotecas](https://drive.google.com/file/d/0B_WTuFAmL6ZEMnVjUG1WeUpTYTQ) e descompacte-as em /opt/jboss-soa-p-5/jboss-as/server/sigadoc/lib
- Use o arquivo [jboss-service.xml](https://drive.google.com/file/d/0B_WTuFAmL6ZEWFhQdlJmcWxNam8) em /opt/jboss-soa-p-5/jboss-as/server/sigadoc/conf para a correta configuração da localização das bibliotecas mencionadas