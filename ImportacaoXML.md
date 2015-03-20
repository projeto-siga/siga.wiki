# Descrição da importação de arquivos XML para a base corporativa

# Introdução

O SIGA possui uma base de dados de usuários e órgãos que são alimentadas via arquivos XML. Este documento possui informações referentes a essa importação de dados.

# Descrição

O SIGA importa a base de usuários de arquivos XML em um formato pré-definido e insere os dados em seu banco de dados. 

A importação é realizada pelo módulo ImportarXML que é um arquivo jar programado para ser executado periodicamente.

# Criando o seu órgão no banco de dados

Antes de importar o XML para o seu banco de dados, você deve criar o órgão diretamente no banco de dados. Segue o comando de exemplo:

    Insert into CP_ORGAO_USUARIO (ID_ORGAO_USU,NM_ORGAO_USU,MUNICIPIO_ORGAO_USU,SIGLA_ORGAO_USU,UF_ORGAO_USU,ACRONIMO_ORGAO_USU) values (102,'Tribunal de Justiça do Estado do Rio de Janeiro','Rio de Janeiro','JR','RJ','TJRX');

onde
    ID_ORGAO_USU - ID do órgão. Qualquer ID livre para a tabela cp_orgao_usuario
    
    NM_ORGAO_USU - Nome por extenso do órgão
    
    MUNICIPIO_ORGAO_USU - Munício on de está localizado o órgão
    
    SIGLA_ORGAO_USU - corresponde às duas letras que devem ser acrescentadas à matrícula do durante o login (SIGLA+MATRICULA, por exemplo JR12345)
    
    UF_ORGAO_USU - Sigla da unidade federativa
    
    ACRONIMO_ORGAO_USU - corresponde ao campo *orgaoUsuario* do XML
    

# O programa importarxml.jar

Faça o donwload do importador de XML na página [Versoes do Siga](https://code.google.com/p/projeto-siga/wiki/VersoesSIGA). A última versão do importador está na versão 3.4.0 com o nome siga-cp-sinc-one.jar

## OU

Para você gerar o importarxml.jar:

1. No eclipse, clique no botão direito do mouse no projeto [siga-cp-sinc](http://code.google.com/p/projeto-siga/source/browse) e clique em "export...";
1. Escolha a opção "Runnable Jar file";
1. Selecione a opção "Package required libraries into generated JAR" para enviar as bibiotecas dentro do arquivo .jar que será exportado;
1. Clique no botão "Export"

# Agendando o ImportarXML

O importarxml.jar deve ser executado da seguinte maneira:

    
    java [-Dsiga.properties.file=CAMINHO_DO_ARQUIVO_siga.properties] -jar [CAMINHO_DO_ARQUIVO_importarxml]/importarxml.jar -[ambiente] -[localidade]
    
    onde:
    
    ambiente   --> desenv, prod ou homolo
    localidade --> sjrj,trf2, sjes ou -url=ENDEREÇO_DE_UM_XML
    

**OBS:** Se o arquivo siga.properties estiver no mesmo diretório do importarxml.jar, o parâmetro -Dsiga.properties.file pode ser omitido.

Exemplo1:

    java -Dsiga.properties.file=/usr/local/jboss4/server/default/conf/siga.properties -jar /home/tomcat/importarxml.jar -homolo -trf2

ou 

    java -Dsiga.properties.file=/usr/local/jboss4/server/default/conf/siga.properties -jar /home/tomcat/importarxml.jar -desenv -url http://127.0.0.1/arquivo.xml

Exemplo 2 (Arquivo no file system)
    java -Dsiga.properties.file=/usr/local/jboss4/server/default/conf/siga.properties -jar /home/tomcat/importarxml.jar -desenv -url file:///arquivo.xml

Configure o cron (através do comando `crontab -e` no linux) para executar periodicamente o importarxml.jar. (Se você não sabe o que é o cron, tente começar por [aqui](http://pt.wikipedia.org/wiki/Crontab))


Exemplo de cron:
    #Prod - manhã----------------------------------------------
    0 3 * * * java -Dsiga.properties.file=/usr/local/jboss4/server/default/conf/siga.properties -jar /home/tomcat/importarxml.jar -prod -sjrj
    0 1 * * * java -Dsiga.properties.file=/usr/local/jboss4/server/default/conf/siga.properties -jar /home/tomcat/importarxml.jar -prod -sjes
    0 2 * * * java -Dsiga.properties.file=/usr/local/jboss4/server/default/conf/siga.properties -jar /home/tomcat/importarxml.jar -prod -trf2
    0 4 * * * java -Dsiga.properties.file=/usr/local/jboss4/server/default/conf/siga.properties -jar /home/tomcat/importarxml.jar -prod -url http://127.0.0.1/arquivo.xml

# Exemplo simples de XML
```
<?xml version="1.0" encoding="ISO-8859-1"?>
<base orgaoUsuario="AM">
<cargos>
<cargo nome="ANALISTA JUDICIARIO" id="240001"/>
</cargos>
<funcoes>
<funcao nome="ASSISTENTE I" id="3"/>
</funcoes>
<lotacoes>
<lotacao nome="DESENVOLVIMENTO" id="8631" idPai="8630" sigla="DESENV" tipoLotacao="Unidade da Administração" /> 
<lotacao nome="SECRETARIA DE INFORMÁTICA" id="8630" idPai="" sigla="INFO" tipoLotacao="Unidade da Administração" /> 
</lotacoes>
<pessoas>
<pessoa nome="ANGELICA" id="148238" funcaoConfianca="" email="angelica@teste.com.br" lotacao="8631" situacao="1" cargo="240001" matricula="32017" grauInstrucao="" tipoSanguineo="A+" naturalidade="SC" nacionalidade="BRASILEIRA" dtNascimento="17091976" sexo="F" cpf="67648659492" rua="" bairro="" cidade="" uf="" cep="" dtInicioExercicio="" atoNomeacao="" dtNomeacao="" dtAtoPublicacao="" dtPosse="" padraoReferencia="" rg="12345678-9" rgOrgao="DIC" rgUf="" rgDtExp="02072008" estCivil="" sigla="AHP" tipo="" />
</pessoas>
</base>
```
# Referências

[Roteiro de Importação do XML](http://code.google.com/p/projeto-siga/downloads/detail?name=SIGA%20-%20Roteiro%20de%20Importa%C3%A7%C3%A3o.doc&can=2&q=)