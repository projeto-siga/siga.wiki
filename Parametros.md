O Siga espera encontrar vários parâmetros definidos como variáveis de ambiente. No caso do JBoss em modo standalone, estes parâmetros podem ser no arquivo standalone.xml.

A lista completa de parâmetros pode ser vista abaixo:

### GraphViz

Recebe a URL do método /svg do microserviço que gera gráficos SVG a partir de definições no padrão "Dot", como por exemplo:
```XML
<property name="graphviz.url" value="https://localhost:8080/vizservice/svg"/>
```

A configuração deste parâmetro é opcional, mas ambientes que tenham restrições de largura de banda devem sempre optar pelo microserviço.

Mais detalhes podem ser vistos em [GraphViz](GraphViz).

### Autenticação JWT

O Siga não utiliza mais autenticação SAML e Picketlink. Em substituição, foi desenvolvido um sistema de autenticação JWT e passou a ser obrigatório informar uma senha que será utilizada para assinar os tokens JWT, garantindo a segurança da autenticação. Essa senha, bem como as demais propriedades configuradas para o Siga, deve ser sigilosas pois qualquer pessoa em posse dessa informação poderia forjar um login ou extrair dados sigilosos do sistema. Recomenda-se o preenchimento com uma GUID [aleatória](https://www.guidgenerator.com/), pois é uma string longa e complexa.

```XML
<property name="idp.jwt.modulo.pwd.sigaidp" value="***GUID***"/>
```

### Página de Autenticação de Documentos

A página de autenticação requer um cuidado especial, pois ela pode expor documentos - inclusive sigilosos - para usuário não logados no sistema. Para garantir a segurança, o Siga passou a se valer de um serviço web chamado [Google Recaptcha](https://www.google.com/recaptcha). Antes de preencher as propriedades abaixo, será necessário se cadastrar no Recaptcha e obter uma chave (key) e uma senha (passward). Depois, basta informá-las nas propriedades abaixo. Além disso, o Siga também cria um token JWT especial para proteger o documento, e precisa de uma senha para manter a segurança, esta senha deve ser preenchida com uma GUID [aleatória](https://www.guidgenerator.com/).

```XML
<property name="siga.ex.autenticacao.recaptcha.key" value="***KEY***/>
<property name="siga.ex.autenticacao.recaptcha.pwd" value="***PASSWORD***"/>
<property name="siga.ex.autenticacao.pwd" value="***GUID***"/>
```

### X-Jus

```XML
<property name="xjus.url" value="https://x-jus-trf2.appspot.com/api/v1/index/sigat/query"/>
<property name="xjus.jwt.secret" value="***GUID***"/>
<property name="xjus.permalink.url" value="/siga/permalink/"/>
<property name="xjus.password" value="***GUID***"/>
```
