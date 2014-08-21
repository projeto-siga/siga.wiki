# Documento que descreve o arquivo siga.properties.

# Introdução

O siga e seus módulos possuem configurações que dependem do ambiente no qual estão instalados. Tais configurações ficam no arquivo chamado siga.properties.

**Atenção:** A versão de código aberto do siga possui diversos arquivos siga.properties espalhados nos módulos. Apenas a versão interna da Seção Judiciária do Rio de Janeiro (SJRJ) possui a versão com um único arquivo siga.properties. Portanto, se você usa a versão de código aberto, desconsidere este documento. Em breve a versão de código aberto estará em conformidade com a versão interna utilizada pela SJRJ e, a partir daí, este documento será válido para ambas as versões.


# siga.properties

## Instalação

O arquivo siga.properties é lido no momento de inicialização do JBOSS. Para isso é necessária a execução dos seguintes passos:

- O arquivo siga.properties deve estar localizado no caminho :

{{{<JBOSS_HOME>/server/default/conf/siga.properties}}}

onde, {{{<JBOSS_HOME>}}} é o caminho do servidor de aplicações (No caso, o caminho do JBOSS).

- Configure o arquivo:

{{{<JBOSS_HOME>/server/default/deploy/properties-service.xml}}}

com o seguinte conteúdo:

      <attribute name="URLList">
          ./conf/siga.properties
      </attribute>

## Descrição

O arquivo siga.properties é cum coleção de propriedades colocadas no formato:

nome_da_propriedade = valor_da_propriedade

ex: 

siga.properties.versao=1

Por padrão, os nomes das propriedade são iniciadas com o prefixo do módulo do siga, seguido do órgão, do ambiente e, por fim o nome da proriedade de fato. Os nomes são separados por ponto (.), podendo temabém o ponto (.) definir algum nível hierárquico nas propriedades. De qualquer modo, apenas o nome da propriedade é obrigatório. 

O esquema é similar a :

{{{[= valor}}}

Ex:
    siga.sjrj.desenv.siga.integracao.ldap	=	true
    siga.trf2.desenv.siga.integracao.ldap	=	false
    siga.cp.sinc.xml.servidor.debug         =       false
 
OBS: A propriedade siga.properties.versao é obrigatória.

O {{{[PREFIXO_DO_MODULO_SIGA](PREFIXO_DO_MODULO_SIGA].[SIGLA_DO_ORGAO].[AMBIENTE].nome_da_propriedade)}}} indica em qual módulo do siga a propriedade é válida. 

Se as partes opcionais da propriedade ({{{[[SIGLA_DO_ORGAO](PREFIXO_DO_MODULO_SIGA],) e [AMBIENTE]}}}) não forem informadas ou alguma for omitida, o siga tenta resolver o nome da propriedade eliminando as partes opcionais, da esquerda para a direita, até chegar no nome da propriedade.

Ex: Se o siga solicitar a propriedade 

{{{siga.integracao.ldap}}}

e estiver a seguinte propriedade definida no arquivo siga.properties:

{{{siga.sjrj.desenv.siga.integracao.ldap	=	true}}}

O siga tentará:

    siga.sjrj.desenv.siga.integracao.ldap
         sjrj.desenv.siga.integracao.ldap
              desenv.siga.integracao.ldap
                     siga.integracao.ldap (neste ponto o siga consegue obter a propriedade)

Se a propriedade solicitada pelo siga fosse:

{{{desenv.siga.integracao.ldap}}}

O siga tentará:

    siga.sjrj.desenv.siga.integracao.ldap
         sjrj.desenv.siga.integracao.ldap
              desenv.siga.integracao.ldap (neste ponto o siga consegue obter a propriedade)

Agora, se o siga solicitar:

{{{producao.siga.integracao.ldap}}} - Valor específico para o ambiente de produção

O siga tentará:

    siga.sjrj.desenv.siga.integracao.ldap
         sjrj.desenv.siga.integracao.ldap
              desenv.siga.integracao.ldap 
                     siga.integracao.ldap
                          integracao.ldap
                                     ldap 
    (nenhuma propriedade definida bate com a propriedade {{producao.siga.integracao.ldap}}}

O siga não conseguirá ler a propriedade.


## Módulos

Os módulos e seus prefixos são definidos como abaixo. Caso você estja desenvolvendo algum módulo que use propriedades tente seguir o padrão.

    siga-cp           siga.cp 
    siga-ex           siga.ex 
    siga-ldap         siga.ldap 
    siga-base         siga.base 
    siga-cd-base      siga.cd.base 

Exemplo de siga.properties:
    ###################################
    ##    CONFIGURAÇÕES GERAIS       ##
    ###################################
    siga.properties.versao=1
    
    jfrj.ambiente=desenv
    siga.use.datasource=true
    isVersionTest=false
    isBaseTest=false
    isWorkflowEnabled=true
    
    #Envio de Email
    servidor.smtp=<NOME_DO_SERVIDOR>
    servidor.smtp.porta=<NUMERO_DA_PORTA>
    servidor.smtp.auth = true
    servidor.smtp.auth.usuario=<NOME_DO_USUARIO>
    servidor.smtp.auth.senha=<SENHA_DO_USUARIO>
    
    servidor.smtp.debug=false
    servidor.smtp.usuario.remetente=Administrador do Siga<sigadocs@teste.com.br>
    
    
    # ################### 
    # #####siga.base##### 
    # ################### 
    
    # -- validator --
    siga.base.errors.maxlength={0} não pode ter mais de {1} caracteres.
    siga.base.errors.minlength={0} não pode ter menos de {1} caracteres.
    siga.base.errors.range={0} is not in the range {1} through {2}.
    siga.base.errors.required={0} é obrigatório.
    
    # -- welcome --
    siga.base.welcome.title=AUTENTICADOR
    siga.base.welcome.heading=Bem Vindo!
    siga.base.welcome.nomeSistema=AUTENTICADOR 1.0 - Módulo de Administração de Usuários
    
    # -- Texto dos BOTÕES
    siga.base.botao.submeter=Gravar
    siga.base.botao.cancelar=Cancelar
    #-- Administracao
    siga.base.usuario.nome=Nome do Usuário
    siga.base.usuario.senhaAtual=Senha atual
    siga.base.usuario.senhaNova=Senha nova
    siga.base.usuario.senhaConfirma=Confirmação de senha
    siga.base.usuario.cpf=CPF
    siga.base.usuario.matricula=Matrícula
    siga.base.usuario.sesb=RJ
    
    
    # ################### 
    # #####  siga   ##### 
    # ################### 
    
    #
    #Para ativar a sincronização:1) defina do DN 
    #de usuários para a sua localidadeno arquivo
    #siga.properties do projeto siga-ldap. 2) a
    #variável "ambiente" deve estar definida no
    #arquivo propertis-service.xml do jboss 3)
    # defina o parametro siga.integracao.ldap = true
    # nesse arquivo. 
    
    siga.sjrj.desenv.siga.integracao.ldap	=	true
    siga.sjrj.prod.siga.integracao.ldap	=	false
    
    #trf.prod.siga.integracao.ldap	=	false
    #sjes.prod.siga.integracao.ldap	=	false
    
    
    ######################## 
    ### siga.cp.sinc.xml  ## 
    ######################## 
    
    #Envio de Email
    #siga.cp.sinc.xml.servidor.smtp=mail
    siga.cp.sinc.xml.servidor.debug=false
    siga.cp.sinc.xml.servidor.usuario.remetente=Administrador do SIGA<no-reply@teste.com.br>
    
    # Configuracao do geraxml
    siga.cp.sinc.xml.lista.destinatario=nome1@teste.com.br,nome2.teste.com.br
    
    #url.sjes=file:///C:/var/jfes2.xml
    #url.sjes=file:///C:/var/jfes.xml
    siga.cp.sinc.xml.url.sjes=
    #url.trf2=file:///C:/rhtrf2.xml
    #url.trf2=
    siga.cp.sinc.xml.url.trf2=
    siga.cp.sinc.xml.url.sjrj=
    siga.cp.sinc.xml.url.cjf=
    
    
    ####################### 
    ### siga.cp.sinc.ldap## 
    ####################### 
    
    #Este arquivo é carregado pela classe SincProperties
    
    #CONFIGURAÇÕES GERAIS
    
    #MODO DE EXCLUSÃO DO USUÁRIO 
    #true - exclui o usuário do AD
    #false- apenas desativa o usuário e move o objeto para uma OU
    #OBS: ao definir como true, os usuários inativos devem ser removidos manualmente. 
    #Eles não serão removidos no sincronismo.
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.modo_exclusao_usuario_ativo		=	false
    
    #MODO DE EXCLUSÃO DE GRUPO
    #true - exclui o grupo do AD
    #false- apenas move o objeto para uma OU
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.modo_exclusao_grupo_ativo		=	false
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.sincronizar_grupos_seguranca		=	true
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.padronizador.ignoraUsuariosConvertidos		=	true   
    
    #sinc.localidade					= 	sjrj
    #sinc.localidade				= 	trf
    #sinc.localidade				= 	sjes
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.localidade.id				= 	1
    #trf.desenv.sinc.ldap.localidade.id				= 	2
    #sjes.desenv.sinc.ldap.localidade.id				= 	3
    
    #CONFIGURAÇÕES POR LOCALIDADE
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.localidade.prefixoMatricula	=	RJ
    #trf.desenv.sjrj.sinc.ldap.lsjrj.desenv.sinc.ldap.ixoMatricula	=	T2
    #sjes.desenv.sjrj.sinc.ldap.localidade.prefixoMatricula	=	ES
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.servico.filesystem.secretaria.id 		= 6
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.servico.filesystem.gabinete.id 		= 7
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.servico.filesystem.juiz.id 			= 8
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.servico.filesystem.pub.id 			= 9
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.servico.filesystem.raiz.id 			= 10
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.situacaofuncional.ativo.id		=	1
    
    #AMBIENTE_TESTE_AD_VIRTUAL
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.ssl					=	true
    #sinc.ldap.usuario --> "DN do usuário" ou "samaccountname@dominio" 
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.home_mdb				=	CN=Coord,CN=CoordOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    sjrj.desenv.sinc.ldap.home_mta 				= 	CN=Microsoft MTA,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.legacy_exchange_dn 	= 	/o=First Organization/ou=Exchange Administrative Group (FYDIBOHF23SPDLT)/cn=Recipients/cn=
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exch_home_server_name =  	/o=First Organization/ou=Exchange Administrative Group (FYDIBOHF23SPDLT)/cn=Configuration/cn=Servers/cn=CSISEXC
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.keystore				=	C\:\\Desenvolvimento\\jdk1.6.0\\jre\\lib\\security\\cacerts
    #sjrj.desenv.sinc.ldap.keystore				=	/usr/local/java/jre/lib/security/cacerts
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.bd.stringConexao		=	jdbc:oracle:thin:@localhost:1521:mcl
    #sjrj.desenv.sinc.ldap.bd.stringConexao		=	jdbc:oracle:thin:@localhost:1521:homolo
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.bd.usuario			=	<NOME_DO_USUARIO>
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.bd.senha				=	<SENHA_DO_USUARIO>
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.dominio_email.0			=	@teste.local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.dominio_email.1			=	@teste.com.br
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.dominio_email.2			=	@teste.com.br
    
    #caminhos na árvore do AD
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.dominioDN									=	DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.container.gestaoIdentidadeDN				=	OU=Gestao de Identidade,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.container.contatosDN						=	OU=Contatos,OU=Gestao de Identidade,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.container.gruposDistribuicaoDN			=	OU=Grupos de Distribuicao,OU=Gestao de Identidade,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.container.gruposDistribuicaoInativosDN	=	OU=Grupos de Distribuicao Inativos,OU=Gestao de Identidade,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.container.gruposSegurancaDN				=	OU=Grupos de Seguranca,OU=Gestao de Identidade,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.container.gruposSegurancaInativosDN		=	OU=Grupos de Seguranca Inativos,OU=Gestao de Identidade,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.container.usuariosDN						=	OU=Usuarios,OU=Gestao de Identidade,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.container.usuariosInativosDN				=	OU=Usuarios Inativos,OU=Gestao de Identidade,DC=csis,DC=local
    
    #Script a ser execudado pelo usuário do AD ao fazer o logon
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.usuario.scriptPath	=	kix32.exe
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.ntfs.servidor	=	<IP_DO_SERVIDOR>
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.ntfs.usuario	=	<NOME_DO_USUARIO>
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.ntfs.senha	=	<SENHA_DO_USUARIO>
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.ntfs.pathRaiz	=	c\:\\dados
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.ntfs.executarPsexecNaSaida	=	true
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.ntfs.excluirArquivoNaSaida	=	false
    
    ############################
    ### PREFIXOS E SUFIXOS #####
    ############################
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.prefixo.objeto.excluido	=	delete_
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.sufixo.objeto.excluido	=	
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.prefixo.grupo.distr.manual.email	=	
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.sufixo.grupo.distr.manual.email	=	_email_gd
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.prefixo.grupo.distr.auto	=	ts
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.sufixo.grupo.distr.auto	=	_gd
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.prefixo.grupo.seg.auto	=
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.sufixo.grupo.seg.auto		=	_gs
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.prefixo.grupo.seg.auto.secretaria		=	
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.sufixo.grupo.seg.auto.secretaria		=	_sec_gs
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.prefixo.grupo.seg.auto.gabinete		=	
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.sufixo.grupo.seg.auto.gabinete		=	_gab_gs
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.prefixo.grupo.seg.auto.juiz		=	
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.sufixo.grupo.seg.auto.juiz		=	_juiz_gs
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.prefixo.grupo.seg.auto.pub		=	
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.sufixo.grupo.seg.auto.pub		=	_pub_gs
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.prefixo.grupo.seg.manual.perfil	=	
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.sufixo.grupo.seg.manual.perfil	=	_perfil_gs
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.prefixo.grupo.seg.manual.perfiljee	=	
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.sufixo.grupo.seg.manual.perfiljee	=	_perfiljee_gs
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.contatosOcultosDasListas	=	TRUE
    
    #homeMDB (banco de dados)
    #siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.homeMDB.base	=	CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.homeMDB.0	=	CN=Coord,CN=CoordOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.homeMDB.1	=	CN=DirSub,CN=DirSubOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.homeMDB.2	=	CN=Estagiario,CN=EstagiarioOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.homeMDB.3	=	CN=Juizes,CN=JuizesOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.homeMDB.4	=	CN=Prestador,CN=PrestadorOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.homeMDB.5	=	CN=ServidorAaF,CN=ServidorAaFOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.homeMDB.6	=	CN=ServidorGaL,CN=ServidorGaLOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.homeMDB.7	=	CN=ServidorMaR,CN=ServidorMaROriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.homeMDB.8	=	CN=ServidorSaZ,CN=ServidorSaZOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.homeMDB.9	=	CN=SupervChefeAssOfJust,CN=SupervChefeAssOfJustOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    
    #msExchMailboxTemplateLink (diretiva/política de rentenção)
    #PRODUÇÃO:	siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.templateLink.base	=	CN=ELC Mailbox Policies,CN=JFRJ,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=corp,DC=jfrj,DC=gov,DC=br 
    		
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.templateLink.0		=	CN=Politica Servidores,CN=ELC Mailbox Policies,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.templateLink.1		=	CN=Politica Prestadores,CN=ELC Mailbox Policies,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.templateLink.2		=	CN=Politica Estag.,CN=ELC Mailbox Policies,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.templateLink.3		=	CN=Politica Juizes,CN=ELC Mailbox Policies,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    
    #Regras para novas caixas de correio do exchange
    #sintaxe:	sinc.ldap.exchange.regraNovaCaixa.N	=	x.y@z
    #onde:		N --> número de ordem da configuração
    #			x --> número do homeMDB 		(ex: sinc.ldap.exchange.homeMDB.3)
    #			y --> número do templateLink	(ex: sinc.ldap.exchange.templateLink.2)
    #			z --> expressão que resultará nas pessoas atingidas pela regra 
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.regraNovaCaixa.0		=	4.4@pessoa.cargo != null && pessoa.cargo.nomeCargo.startsWith("JUIZ")
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.regraNovaCaixa.1		=	2.1@pessoa.funcaoConfianca != null && pessoa.funcaoConfianca.nomeFuncao.startsWith("DIRETOR")
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.regraNovaCaixa.2		=	1.1@pessoa.funcaoConfianca != null && pessoa.funcaoConfianca.nomeFuncao.startsWith("COORDENADOR")
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.regraNovaCaixa.3		=	10.1@(pessoa.cargo != null && (pessoa.cargo.nomeCargo.startsWith("OFICIAL DE JUS") || pessoa.cargo.nomeCargo.contains("MANDADOS"))) || (pessoa.funcaoConfianca != null && (pessoa.funcaoConfianca.nomeFuncao.startsWith("CHEFE") || pessoa.funcaoConfianca.nomeFuncao.startsWith("SUPERVISOR") || pessoa.funcaoConfianca.nomeFuncao.equals("ASSISTENTE V") || pessoa.funcaoConfianca.nomeFuncao.equals("ASSISTENTE IV")))
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.regraNovaCaixa.4		=3.3@pessoa.cargo \!\= null && (pessoa.cargo.nomeCargo.startsWith("ESTAGI") || pessoa.cargo.nomeCargo.startsWith("Estagi")) 
    #siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.regraNovaCaixa.5		=	5.2@query_prestador
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.regraNovaCaixa.5		=6.1@pessoa.nomePessoa.substring(0, 1).matches("[A-F]") 
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.regraNovaCaixa.6		=	7.1@pessoa.nomePessoa.substring(0, 1).matches("[G-L]")
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.regraNovaCaixa.7		=	8.1@pessoa.nomePessoa.substring(0, 1).matches("[M-R]")
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.exchange.regraNovaCaixa.8		=	9.1@pessoa.nomePessoa.substring(0, 1).matches("[S-Z]")
    
    siga.cp.sinc.ldap.sjrj.desenv.sinc.ldap.msExchPoliciesExcluded	= 		{26491cfc-9e50-4857-861b-0cb8df22b5d7}
    
    
    #-------------------------------------------------------------
    #PRODUCAO
    #-------------------------------------------------------------
    
    
    #CONFIGURAÇÕES GERAIS
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.modo_exclusao_usuario_ativo		=	false
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.modo_exclusao_grupo_ativo		=	false
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.sincronizar_grupos_seguranca		=	true  
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.localidade.id				= 	1
    
    #CONFIGURAÇÕES POR LOCALIDADE
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.localidade.prefixoMatricula	=	RJ
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.servico.filesystem.secretaria.id 		= 6
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.servico.filesystem.gabinete.id 		= 7
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.servico.filesystem.juiz.id 			= 8
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.servico.filesystem.pub.id 			= 9
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.servico.filesystem.raiz.id 			= 10
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.situacaofuncional.ativo.id		=	1
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.ssl					=	true
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.home_mdb				=	CN=Coord,CN=CoordOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=corp,DC=jfrj,DC=gov,DC=br
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.home_mta 				= 	CN=Microsoft MTA,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=corp,DC=jfrj,DC=gov,DC=br
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.legacy_exchange_dn 	= 	/o=First Organization/ou=Exchange Administrative Group (FYDIBOHF23SPDLT)/cn=Recipients/cn=
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exch_home_server_name =  	/o=First Organization/ou=Exchange Administrative Group (FYDIBOHF23SPDLT)/cn=Configuration/cn=Servers/cn=CSISEXC
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.keystore				=	/usr/local/java/jre/lib/security/cacerts
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.bd.stringConexao		=	jdbc:oracle:thin:@localhost:1521:producao
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.bd.usuario				=	<NOME_DO_USUARIO>
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.bd.senha				=	<SENHA_DO_USUARIO>
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.dominio_email.0			=	@teste.com.br
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.dominio_email.1			=	@teste.com.br
    
    #caminhos na árvore do AD
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.dominioDN									=	DC=corp,DC=jfrj,DC=gov,DC=br
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.container.gestaoIdentidadeDN				=	OU=Gestao de Identidade,DC=corp,DC=jfrj,DC=gov,DC=br
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.container.contatosDN						=	OU=Contatos,OU=Gestao de Identidade,DC=corp,DC=jfrj,DC=gov,DC=br
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.container.gruposDistribuicaoDN			=	OU=Grupos de Distribuicao,OU=Gestao de Identidade,DC=corp,DC=jfrj,DC=gov,DC=br
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.container.gruposDistribuicaoInativosDN	=	OU=Grupos de Distribuicao Inativos,OU=Gestao de Identidade,DC=corp,DC=jfrj,DC=gov,DC=br
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.container.gruposSegurancaDN				=	OU=Grupos de Seguranca,OU=Gestao de Identidade,DC=corp,DC=jfrj,DC=gov,DC=br
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.container.gruposSegurancaInativosDN		=	OU=Grupos de Seguranca Inativos,OU=Gestao de Identidade,DC=corp,DC=jfrj,DC=gov,DC=br
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.container.usuariosDN						=	OU=Usuarios,OU=Gestao de Identidade,DC=corp,DC=jfrj,DC=gov,DC=br
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.container.usuariosInativosDN				=	OU=Usuarios Inativos,OU=Gestao de Identidade,DC=corp,DC=jfrj,DC=gov,DC=br
    
    #Script a ser execudado pelo usuário do AD ao fazer o logon
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.usuario.scriptPath	=	kix32.exe
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.ntfs.servidor	=	<IP_DO_SERVIDOR>
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.ntfs.usuario	=	<NOME_DO_USUARIO>
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.ntfs.senha	=	<SENHA_DO_USUARIO>
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.ntfs.pathRaiz	=	c\:\\dados
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.ntfs.executarPsexecNaSaida	=	true
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.ntfs.excluirArquivoNaSaida	=	false
    
    ############################
    ### PREFIXOS E SUFIXOS #####
    ############################
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.prefixo.objeto.excluido	=	delete_
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.sufixo.objeto.excluido	=	
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.prefixo.grupo.distr.manual.email	=	
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.sufixo.grupo.distr.manual.email	=	_email_gd
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.prefixo.grupo.distr.auto	=	ts
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.sufixo.grupo.distr.auto	=	_gd
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.prefixo.grupo.seg.auto	=
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.sufixo.grupo.seg.auto		=	_gs
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.prefixo.grupo.seg.auto.secretaria		=	
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.sufixo.grupo.seg.auto.secretaria		=	_sec_gs
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.prefixo.grupo.seg.auto.gabinete		=	
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.sufixo.grupo.seg.auto.gabinete		=	_gab_gs
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.prefixo.grupo.seg.auto.juiz		=	
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.sufixo.grupo.seg.auto.juiz		=	_juiz_gs
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.prefixo.grupo.seg.auto.pub		=	
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.sufixo.grupo.seg.auto.pub		=	_pub_gs
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.prefixo.grupo.seg.manual.perfil	=	
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.sufixo.grupo.seg.manual.perfil	=	_perfil_gs
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.prefixo.grupo.seg.manual.perfiljee	=	
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.sufixo.grupo.seg.manual.perfiljee	=	_perfiljee_gs
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.contatosOcultosDasListas	=	TRUE
    
    #homeMDB (banco de dados)
    #siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.homeMDB.base	=	CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.homeMDB.0	=	CN=Coord,CN=CoordOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.homeMDB.1	=	CN=DirSub,CN=DirSubOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.homeMDB.2	=	CN=Estagiario,CN=EstagiarioOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.homeMDB.3	=	CN=Juizes,CN=JuizesOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.homeMDB.4	=	CN=Prestador,CN=PrestadorOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.homeMDB.5	=	CN=ServidorAaF,CN=ServidorAaFOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.homeMDB.6	=	CN=ServidorGaL,CN=ServidorGaLOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.homeMDB.7	=	CN=ServidorMaR,CN=ServidorMaROriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.homeMDB.8	=	CN=ServidorSaZ,CN=ServidorSaZOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.homeMDB.9	=	CN=SupervChefeAssOfJust,CN=SupervChefeAssOfJustOriginal,CN=InformationStore,CN=CSISEXC,CN=Servers,CN=Exchange Administrative Group (FYDIBOHF23SPDLT),CN=Administrative Groups,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    
    #msExchMailboxTemplateLink (diretiva/política de rentenção)
    #PRODUÇÃO:	siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.templateLink.base	=	CN=ELC Mailbox Policies,CN=JFRJ,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=corp,DC=jfrj,DC=gov,DC=br 
    		
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.templateLink.0		=	CN=Politica Servidores,CN=ELC Mailbox Policies,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.templateLink.1		=	CN=Politica Prestadores,CN=ELC Mailbox Policies,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.templateLink.2		=	CN=Politica Estag.,CN=ELC Mailbox Policies,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.templateLink.3		=	CN=Politica Juizes,CN=ELC Mailbox Policies,CN=First Organization,CN=Microsoft Exchange,CN=Services,CN=Configuration,DC=csis,DC=local
    
    #Regras para novas caixas de correio do exchange
    #sintaxe:	sinc.ldap.exchange.regraNovaCaixa.N	=	x.y@z
    #onde:		N --> número de ordem da configuração
    #			x --> número do homeMDB 		(ex: sinc.ldap.exchange.homeMDB.3)
    #			y --> número do templateLink	(ex: sinc.ldap.exchange.templateLink.2)
    #			z --> expressão que resultará nas pessoas atingidas pela regra 
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.regraNovaCaixa.0		=	4.4@pessoa.cargo != null && pessoa.cargo.nomeCargo.startsWith("JUIZ")
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.regraNovaCaixa.1		=	2.1@pessoa.funcaoConfianca != null && pessoa.funcaoConfianca.nomeFuncao.startsWith("DIRETOR")
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.regraNovaCaixa.2		=	1.1@pessoa.funcaoConfianca != null && pessoa.funcaoConfianca.nomeFuncao.startsWith("COORDENADOR")
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.regraNovaCaixa.3		=	10.1@(pessoa.cargo != null && (pessoa.cargo.nomeCargo.startsWith("OFICIAL DE JUS") || pessoa.cargo.nomeCargo.contains("MANDADOS"))) || (pessoa.funcaoConfianca != null && (pessoa.funcaoConfianca.nomeFuncao.startsWith("CHEFE") || pessoa.funcaoConfianca.nomeFuncao.startsWith("SUPERVISOR") || pessoa.funcaoConfianca.nomeFuncao.equals("ASSISTENTE V") || pessoa.funcaoConfianca.nomeFuncao.equals("ASSISTENTE IV")))
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.regraNovaCaixa.4		=3.3@pessoa.cargo \!\= null && (pessoa.cargo.nomeCargo.startsWith("ESTAGI") || pessoa.cargo.nomeCargo.startsWith("Estagi")) 
    #siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.regraNovaCaixa.5		=	5.2@query_prestador
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.regraNovaCaixa.5		=6.1@pessoa.nomePessoa.substring(0, 1).matches("[A-F]") 
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.regraNovaCaixa.6		=	7.1@pessoa.nomePessoa.substring(0, 1).matches("[G-L]")
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.regraNovaCaixa.7		=	8.1@pessoa.nomePessoa.substring(0, 1).matches("[M-R]")
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.exchange.regraNovaCaixa.8		=	9.1@pessoa.nomePessoa.substring(0, 1).matches("[S-Z]")
    
    siga.cp.sinc.ldap.sjrj.prod.sinc.ldap.msExchPoliciesExcluded	= 		{26491cfc-9e50-4857-861b-0cb8df22b5d7}
    
    
    # ################### 
    # ##    siga.cp    ## 
    # ################### 
    
    #	======================================================
    #		 		Configurações das Localidades
    #	======================================================
    #
    #	........
    siga.cp.municipio.0=Angra dos Reis
    siga.cp.municipio.1=Barra do Piraí
    siga.cp.municipio.2=Cachoeiro do Itapemirim
    siga.cp.municipio.3=Campos
    siga.cp.municipio.4=Duque de Caxias
    siga.cp.municipio.5=Itaboraí
    siga.cp.municipio.6=Itaperuna
    siga.cp.municipio.7=Macaé
    siga.cp.municipio.8=Magé
    siga.cp.municipio.9=Niterói
    siga.cp.municipio.10=Nova Friburgo
    siga.cp.municipio.11=Nova Iguaçu
    siga.cp.municipio.12=Petrópolis
    siga.cp.municipio.13=Resende
    siga.cp.municipio.14=Rio de Janeiro
    siga.cp.municipio.15=São Gonçalo
    siga.cp.municipio.16=São João de Meriti
    siga.cp.municipio.17=São Mateus
    siga.cp.municipio.18=São Pedro da Aldeia
    siga.cp.municipio.19=Teresópolis
    siga.cp.municipio.20=Três Rios
    siga.cp.municipio.21=Vitória
    siga.cp.municipio.22=Volta Redonda 
    #
    #	======================================================
    #		 		Configurações Hibernate /C3PO 
    #	======================================================
    #
    #	Produção	----------------
    #
    #
    #	Desenvolvimento		----------------
    #
    desenv.hibernate.connection.url=jdbc:oracle:thin:@localhost:1521:orcl
    #    Implantação
    # desenv.hibernate.connection.url=jdbc:oracle:thin:@localhost:1521:xe
    #   Corporativo
    desenv.hibernate.connection.username=<NOME_DO_USUARIO>
    desenv.hibernate.connection.password=<SENHA_DO_USUARIO>
    #	...........
    desenv.hibernate.connection.driver_class=oracle.jdbc.driver.OracleDriver
    desenv.c3p0.min_size=5
    desenv.c3p0.max_size=300
    desenv.c3p0.timeout=20
    desenv.c3p0.max_statements=50
    
    # ################### 
    # ##    siga.ex    ## 
    # ################### 
    
    
    # -- DJE --
    siga.ex.prod.dje.servidor=
    siga.ex.desenv.dje.servidor=
    siga.ex.email.baseTeste=Obs. Mensagem enviada pelo sistema de testes. Favor desconsiderar.
    
    # Autenticidade de documentos
    siga.ex.enderecoAutenticidadeDocs	=	www.teste.com.br/ex/docs
    
    # -- Pontos de Extensão --
    
    #editor
    siga.ex.conversor.html.factory	=	br.gov.jfrj.siga.ex.ext.ConversorHTMLFactory
    siga.ex.conversor.html.ext	=	br.gov.jfrj.itextpdf.MyPD4ML
    
    #busca conteudo
    siga.ex.montador.query	=	br.gov.jfrj.siga.hibernate.ext.MontadorQuery
    
    #Assinador
    siga.ex.assinatura.decodificador = br.com.esec.misc.Tools
    siga.ex.assinatura.codeBasePath = http://desenv:8080/siga-ext-assinatura
    siga.ex.assinatura.messagesUrlPath = http://desenv:8080/siga-ext-assinatura
    siga.ex.assinatura.policyUrlPath = http://desenv:8080/siga-ext-assinatura
    
    
    # ################### 
    # ##    siga.ldap  ## 
    # ################### 
    
    siga.ldap.sjrj.desenv.ldap.modo_escrita			=  true
    siga.ldap.sjrj.desenv.ldap.dominio				=	<SEU_DOMINIO>
    siga.ldap.sjrj.desenv.ldap.servidor				=	<IP_DO_SERVIDOR>
    siga.ldap.sjrj.desenv.ldap.porta					=	389
    siga.ldap.sjrj.desenv.ldap.ssl.porta				=	636
    
    siga.ldap.sjrj.desenv.ldap.dnUsuarios	=	OU=Usuarios,OU=Gestao de Identidade,DC=csis,DC=local
    
    siga.ldap.sjrj.desenv.ldap.usuario		=	<NOME_DO_USUARIO>
    siga.ldap.sjrj.desenv.ldap.senha		=	<SENHA_DO_USUARIO>
    
    siga.ldap.sjrj.desenv.ldap.keystore	=	C\:\\Desenvolvimento\\jdk1.6.0\\jre\\lib\\security\\cacerts
    
    #PRODUCAO
    siga.ldap.sjrj.prod.ldap.modo_escrita			=  false
    siga.ldap.sjrj.prod.ldap.dominio				=	<SEU_DOMINIO>
    siga.ldap.sjrj.prod.ldap.servidor				=	corp.teste.com.br
    siga.ldap.sjrj.prod.ldap.porta					=	389
    siga.ldap.sjrj.prod.ldap.ssl.porta				=	636
    
    siga.ldap.sjrj.prod.ldap.dnUsuarios	=	OU=Usuarios,OU=Gestao de Identidade,DC=corp,DC=jfrj,DC=gov,DC=br
    
    siga.ldap.sjrj.prod.ldap.usuario		=	<NOME_DO_USUARIO>
    siga.ldap.sjrj.prod.ldap.senha		=	<SENHA_DO_USUARIO>
    
    siga.ldap.sjrj.prod.ldap.keystore	=	/usr/local/java/jre/lib/security/cacerts
    
    
    ###############
    ### siga.cd ###
    ###############
    
    siga.cd.http.proxyHost = proxy.corp.teste.com.br
    siga.cd.http.proxyPort = 8080
    siga.cd.servidorCarimbo = http://187.48.40.134:318
    siga.cd.tspUrl 			= http://tsp.iaik.at/tsp/TspRequest
    
    ###############
    ### siga.ws ###
    ###############
    
    siga.ws.service.ex.remoteHost = localhost
    siga.ws.service.ex.remotePort = 8080
    
    
    #########################
    ###  TESTE PROP 1    ####
    #########################
    # -- Somente existe em propriedades1
    siga.prop.teste.soTemNaUm=prop1
    # -- Existe em propriedades1 e 2
    siga.prop.teste.temNaUmEDois=prop1
    # -- Existe em propriedades1, 2 e 3
    siga.prop.teste.temNaUmEDoisETres=prop1
    # -- lista
    siga.prop.teste.paramlista.0=zeroNoUm
    siga.prop.teste.paramlista.1=umNoUm
    siga.prop.teste.paramlista.2=doisNoUm
    siga.prop.teste.paramlista.3=trêsNoUm
    
    #########################
    ###  TESTE PROP 2    ####
    #########################
    
    # -- Somente existe em propriedades1
    # -- Existe em propriedades1 e 2
    siga.prop.teste.temNaUmEDois=prop2
    # -- Existe em propriedades1, 2 e 3
    siga.prop.teste.temNaUmEDoisETres=prop2
    # -- somente tem na 2
    siga.prop.teste.soTemNaDois=prop2
    # -- lista
    siga.prop.teste.paramlista.2=doisNoDois
    siga.prop.teste.paramlista.3=trêsNoDois
    
    #########################
    ###  TESTE PROP 3    ####
    #########################
    
    # -- Somente existe em propriedades1
    # -- Existe em propriedades1 e 2
    # -- Existe em propriedades1, 2 e 3
    siga.prop.teste.temNaUmEDoisETres=prop3
    # -- Somente existe em propriedades2
    # -- somente tem na 3
    siga.prop.teste.soTemNaTres=prop3
    # -- somente tem na 3
    siga.prop.teste.vazia=
    # -- lista
    siga.prop.teste.paramlista.3=trêsNoTrês
    siga.prop.teste.paramlista.4=quatroNoTrês


## Referências

Para maiores informações, veja consulte as classes br.gov.jfrj.siga.model.prop.ModeloPropriedade e br.gov.jfrj.siga.model.prop.CarregadorDeModeloPropriedade.