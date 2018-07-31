O Siga espera encontrar vários parâmetros definidos como variáveis de ambiente. No caso do JBoss em modo standalone, estes parâmetros podem ser no arquivo standalone.xml.

A lista completa de parâmetros pode ser vista abaixo:

# Parâmetros incluídos na versão 7.0

### GraphViz

Recebe a URL do método /svg do microserviço que gera gráficos SVG a partir de definições no padrão "Dot", como por exemplo:
```XML
<property name="graphviz.url" value="https://localhost:8080/vizservice/svg"/>
```

A configuração deste parâmetro é opcional, mas ambientes que tenham restrições de largura de banda devem sempre optar pelo microserviço.

Mais detalhes podem ser vistos em [GraphViz](GraphViz).

### Autenticação JWT

O Siga não utiliza mais autenticação SAML e Picketlink. Em substituição, foi desenvolvido um sistema de autenticação JWT e passou a ser obrigatório informar uma senha que será utilizada para assinar os tokens JWT, garantindo a segurança. Essa senha, bem como as demais propriedades configuradas para o Siga, deve ser mantida em segredo pois qualquer pessoa em posse dessa informação poderia forjar um login ou extrair dados sigilosos do sistema. Recomenda-se o preenchimento com uma GUID [aleatória](https://www.guidgenerator.com/), pois é uma string longa e complexa.

```XML
<property name="idp.jwt.modulo.pwd.sigaidp" value="***GUID***"/>
```

### Página de Autenticação de Documentos

A página de autenticação requer um cuidado especial, já que ela pode expor documentos - inclusive sigilosos - para usuário não logados no sistema. Para garantir a segurança, o Siga se vale de um serviço web chamado [Google Recaptcha](https://www.google.com/recaptcha). 

Antes de preencher as propriedades abaixo, será necessário se cadastrar no Recaptcha e obter uma chave (key) e uma senha (passward). Depois, basta informá-las nas propriedades abaixo. 

```XML
<property name="siga.ex.autenticacao.recaptcha.key" value="***KEY***/>
<property name="siga.ex.autenticacao.recaptcha.pwd" value="***PASSWORD***"/>
```

Além disso, o Siga também cria um token JWT especial para proteger o documento, e precisa de uma senha para manter a segurança, esta senha deve ser preenchida com uma GUID [aleatória](https://www.guidgenerator.com/).
```XML
<property name="siga.ex.autenticacao.pwd" value="***GUID***"/>
```

### X-Jus

Uma funcionalidade importante para um sistema de gestão de documentos eletrônicos é a busca textual. Para realizá-la, precisamos de uma estrutura de dados chamada "índice-invertido" e de bibliotecas específicas. Não é objetivo do Siga implementar essas funcionalidades, mas sim interoperar - via webservices - com um sistema de busca textual. É nesse ponto que entra o [X-jus](https://github.com/x-jus/x-jus), um sistema desenvolvido pelo TRF2 especificamente para preencher essa lacuna.

Para que o Siga possa exportar seus documentos para o X-jus, é necessário configurar uma senha que o X-jus utilizará para acessar o webservice do Siga e também o prefixo da URL do permalink.

```XML
<property name="xjus.password" value="***GUID***"/>
<property name="xjus.permalink.url" value="https://siga.jfrj.jus.br/siga/permalink/"/>
```

Para que o Siga possa chamar um webservice do X-jus para realizar a busca textual, deve ser informada a URL onde está instalado o método de busca do X-jus, e também uma senha que o Siga utilizará para assinar um token JWT que contém informações sobre quais documentos sigilosos aquele usuário tem acesso.

```XML
<property name="xjus.url" value="https://x-jus-trf2.appspot.com/api/v1/index/sigat/query"/>
<property name="xjus.jwt.secret" value="***GUID***"/>
```
