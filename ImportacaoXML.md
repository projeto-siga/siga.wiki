# Descrição da importação de arquivos XML para a base corporativa 

![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `FUNCIONA APENAS NO JAVA 7`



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
    

# O programa importador XML

Faça o donwload do importador de XML na página [Versoes do Siga](https://github.com/projeto-siga/siga/releases). A última versão do importador está na versão [5.4.12.2](https://github.com/projeto-siga/siga/releases/download/5.4.12.2/siga-cp-sinc.one-jar.jar) com o nome siga-cp-sinc-one.jar

# Criando um arquivo XML com os dados a serem importados

O programa importador espera como entrada um arquivo XML com os dados a serem inseridos no banco de dados. Então, será necessário montá-lo (exportar o XML com os dados de algum sistema existente ou construí-lo manualmente). Apenas como exemplo, salve o XML abaixo com o nome arquivo.xml:

OBS: **Altere o campo** _orgaoUsuario="ZZ"_ pelo valor definido em _SIGLA_ORGAO_USU_ (descrito na seção "Criando o seu órgão no banco de dados" acima)

	<?xml version="1.0" encoding="ISO-8859-1"?>
	<base orgaoUsuario="ZZ">
		<cargos>
			<cargo nome="ANALISTA JUDICIARIO" id="240001"/>
		</cargos>
		<funcoes>
			<funcao nome="ASSISTENTE I" id="3"/>
		</funcoes>
		<lotacoes>
			<lotacao nome="DESENVOLVIMENTO" id="8631" idPai="8630" sigla="DESENV" /> 
			<lotacao nome="SECRETARIA DE INFORMÁTICA" id="8630" idPai="" sigla="INFO" /> 
		</lotacoes>
		<pessoas>
			<pessoa nome="ANGELICA" id="148238" funcaoConfianca="" email="angelica@teste.com.br" lotacao="8631" situacao="1" cargo="240001" matricula="32017" grauInstrucao="" tipoSanguineo="A+" naturalidade="SC" nacionalidade="BRASILEIRA" dtNascimento="17091976" sexo="F" cpf="11111111111" rua="" bairro="" cidade="" uf="" cep="" dtInicioExercicio="" atoNomeacao="" dtNomeacao="" dtAtoPublicacao="" dtPosse="" padraoReferencia="" rg="12345678-9" rgOrgao="DIC" rgUf="" rgDtExp="02072008" estCivil="" sigla="AHP" tipo="" />
		</pessoas>
	</base>

# Definindo as configurações

É necessário criar um arquivo de propriedades contendo as configurações de conexão ao banco e servidor de e-mail para enviar as notificações de importação. Segue exemplo de arquivo de propriedade chamado siga.properties:

	######################## 
	### siga.cp.sinc.xml  ## 
	######################## 

	#Envio de Email
	siga.cp.sinc.xml.servidor.smtp=SERVIDOR_DE_EMAIL
	siga.cp.sinc.xml.servidor.debug=false
	siga.cp.sinc.xml.servidor.usuario.remetente=Administrador do SIGA<no-reply@jfrj.jus.br>

	# Destinatário dos emails
	siga.cp.sinc.xml.lista.destinatario=EMAIL_1, EMAIL_2

	#Configurações de conexão
	hibernate.connection.url=jdbc:oracle:thin:@[servidor]:1521:[instancia]
	hibernate.connection.username=[usuario]
	hibernate.connection.password=[senha]
	hibernate.connection.driver_class=oracle.jdbc.driver.OracleDriver

	c3p0.min_size=5
	c3p0.max_size=20
	c3p0.timeout=300
	c3p0.max_statements=50


# Executando o programa importador

O siga-cp-sinc.one-jar.jar deve ser executado da seguinte maneira:

    
    java [-Dsiga.properties.file=CAMINHO_DO_ARQUIVO_siga.properties] -jar [CAMINHO_DO_ARQUIVO]/siga-cp-sinc.one-jar.jar -[ambiente] -[localidade]
    
    onde:
    
    ambiente   --> desenv, prod ou homolo
    localidade --> sjrj,trf2, sjes ou -url=ENDEREÇO_DE_UM_XML_A_SER_IMPORTADO
    

**OBS:** Se o arquivo siga.properties estiver no mesmo diretório do siga-cp-sinc.one-jar.jar, o parâmetro -Dsiga.properties.file pode ser omitido.

Exemplo 1 (Arquivo no file system)

    java -Dsiga.properties.file=[CAMINHO_DO_ARQUIVO]/siga.properties -jar [CAMINHO_DO_ARQUIVO]/siga-cp-sinc.one-jar.jar -desenv -url file:///arquivo.xml

Exemplo 2:

    java -Dsiga.properties.file=[CAMINHO_DO_ARQUIVO]/siga.properties -jar [CAMINHO_DO_ARQUIVO]/siga-cp-sinc.one-jar.jar -desenv -url http://127.0.0.1/arquivo.xml

ou 

    java -Dsiga.properties.file=[CAMINHO_DO_ARQUIVO]/siga.properties -jar [CAMINHO_DO_ARQUIVO]/siga-cp-sinc.one-jar.jar -homolo -trf2

# Agendando o programa importador

Configure o cron (através do comando `crontab -e` no linux) para executar periodicamente o siga-cp-sinc.one-jar.jar. (Se você não sabe o que é o cron, tente começar por [aqui](http://pt.wikipedia.org/wiki/Crontab))


Exemplo de cron:

    #Prod - manhã----------------------------------------------
    0 3 * * * java -Dsiga.properties.file=/usr/local/jboss4/server/default/conf/siga.properties -jar /home/tomcat/importarxml.jar -prod -sjrj
    0 1 * * * java -Dsiga.properties.file=/usr/local/jboss4/server/default/conf/siga.properties -jar /home/tomcat/importarxml.jar -prod -sjes
    0 2 * * * java -Dsiga.properties.file=/usr/local/jboss4/server/default/conf/siga.properties -jar /home/tomcat/importarxml.jar -prod -trf2
    0 4 * * * java -Dsiga.properties.file=/usr/local/jboss4/server/default/conf/siga.properties -jar /home/tomcat/importarxml.jar -prod -url http://127.0.0.1/arquivo.xml
	



# Referências

[Roteiro de Importação do XML](https://drive.google.com/file/d/0B_WTuFAmL6ZENjVaOGExcDNfbkE/view?usp=sharing)