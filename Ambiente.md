## Dependências do Projeto
* [Git](https://windows.github.com/)
* [Maven 3.6.3 ou maior] (https://dlcdn.apache.org/maven/maven-3/3.8.2/source/apache-maven-3.8.2-src.zip)
* [Java openJDK 1.8.252 ou maior](https://developers.redhat.com/content-gateway/file/java-1.8.0-openjdk-1.8.0.302-1.b08.dev.redhat.windows.x86_64.zip)
* [JBoss EAP 7.2.0 e aplicar os patchs até o 7.2.7](https://developers.redhat.com/content-gateway/file/jboss-eap-7.2.0.zip)  
* [mysql 8] -
* [oracle 11] - 


### Variáveis de ambiente
* **MAVEN_HOME**=C:\Desenvolvimento\apache-maven-3.2.1  
* **JAVA_HOME**=C:\Program Files\Java\jdk1.7  
* **JBOSS_HOME**=C:\Desenvolvimento\jboss-eap-6.2
* O trecho abaixo deverá ser **ACRESCENTADO** no final da variável **PATH**:
* **PATH**=;%JAVA_HOME%\bin;%MAVEN_HOME%\bin;

#### Testando variáveis de ambiente
Abra um ***novo*** prompt de comando do Windows (cmd) e execute:
```
java -version
mvn -version
```

Ambos deverão mostrar a versão dos respectivos programas, caso mostre erro, algum desses passos foi configurado incorretamente.

## Deploy
Para gerar o pacote para deploy do siga, é necessário entrar no diretório projeto-siga e executa a task package do maven.  
PS: (A primeira vez isso pode demorar bastante).
```
   mvn clean package
```

## JBoss
### Configuração
* Deploy do drive oracle JDBC. Copiar o arquivo ***projeto-siga/configuracao/ojdbc6.jar*** para ***%JBOSS_HOME%/standalone/deployments/***
* Substituir o arquivo ***%JBOSS_HOME%/standalone/configuracao/standalone.xml*** pelo arquivo ***projeto-siga/configuration/standalone.xml***.
* Colocar o arquivo ***projeto-siga/configuracao/siga.properties*** em ***%JBOSS_HOME%/standalone/configuration/***

## Play
* JBoss -> Criar o módulo do Play! Framework, copiando a pasta ***projeto-siga/configuracao/Play/modulo/sigadoc*** em ***%JBOSS_HOME%/modules/***  
* Maven -> Instalar a biblioteca no repositório local do maven executando o arquivo ***projeto-siga/configuracao/Play/maven/configure.bat***

## Fonte do Play
* Para compilar: na pasta framework, executar ant package
### Administração
[Interface de administração](http://localhost:9990)
usuário: admin
password: admin@123

* Start:
Dentro do diretório ***%JBOSS_HOME%/bin executar:
```
standalone.bat
```
* Stop:
```
Ctrl + C
```

