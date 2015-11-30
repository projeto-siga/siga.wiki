# Introdução

O SIGA-DOC possui uma base de dados de modelos de documentos que pode ser sincronizada com diretórios contendo arquivos XML de modelos. Este documento possui informações referentes a essa importação e exportação de modelos.

# Descrição

Os modelos na base de dados do SIGA-DOC podem ser exportados para um arquivo ZIP através do botão "Exportar Zip" que existe na página de edição de modelos.

Para realizar a importação é necessário executar o programa siga-ex-sinc.onejar.jar. Um ou mais diretórios fonte de modelos devem ser especificados no siga.properties, da seguinte forma:

'''
siga.ex.sinc.modelo.diretorio.0=/Users/example/siga-ex-sinc
siga.ex.sinc.modelo.diretorio.alias.0=modelos-basicos
'''

# O programa siga-ex-sinc.jar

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

[Roteiro de Importação do XML](https://drive.google.com/file/d/0B_WTuFAmL6ZENjVaOGExcDNfbkE/view?usp=sharing)