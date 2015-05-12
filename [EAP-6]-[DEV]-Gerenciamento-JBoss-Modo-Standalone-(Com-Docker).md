# Gerenciando JBoss em modo Standalone
## Controle da instância 

**Primeiros passos:**
Acessar o servidor de desenvolvimento via SSH 


* Iniciar o servidor JBoss (e apache)

`sudo sigaDocker start`

* Parar o servidor JBoss (e apache)

`sudo sigaDocker stop`

* Reiniciar o servidor JBoss (e apache)

`sudo sigaDocker restart`

* Leitura de logs

`sudo sigaDocker logs` ou `tail -f /var/log/jboss/sigadoc/server.log` 

## Gerenciamento de aplicações e recursos

### Deploy

Deverá ser realizado via interface: ex: _http://nomedoserver:9990_

1. Acessar a URL de gerenciamento do servidor
2. Entrar com os dados de acesso (usuário e senha)
3. Clicar em *Manage Deployments*
4. Desabilitar o deploy atual que será substituido ( ex: 190315-sigaidp.war ![v](http://upload.wikimedia.org/wikipedia/commons/9/90/Check_mark_23x20_02.svg))
5. O mesmo será desabilitado ( ex: será exibido  190315-sigaidp.war ![x](http://doc.qt.digia.com/qt-5.2/images/cursor-forbidden.png) )
6. Clicar em *add*, selecionar seu novo arquivo para deploy e clicar em *Next*
7. No campo *Name* preencher o nome do projeto segundo padrão versao-projeto.war ( ex: 4.2.0-siga.war )
8. Clicar em *Save*

_O Hot Deploy não funciona em alguns projetos (como sigaex) e é necessário reiniciar o JBoss_


## Gerência de imagens do Docker

###Criando uma nova imagem

Para criar imagens de forma automatizada com o _script_ sigaDocker execute o comando `sigaDocker build`, indicando o ambiente o qual deseja criar uma nova imagem.

```
# sudo sigaDocker build web
Last Build number is: 00008
New Build number will be: 00009
Building New Image! Please wait...

Sending build context to Docker daemon 27.65 kB
Sending build context to Docker daemon
Step 0 : FROM centos:centos7 ---> 34943839435d
Step 1 : MAINTAINER "Anderson Deluiz <anderson.deluiz@xxxxx.com.br>"
---> Using cache
---> df5e588c69c6
Step 2 : RUN yum -y update
---> Using cache
---> 4d9100d0d3c6 Step 3 : RUN yum -y install httpd mod_ssl
---> Using cache
---> cad9489e9a83
Step 4 : RUN sed '/^[^#]/s/^/#/' /etc/httpd/conf.d/welcome.conf > /tmp/welcome.conf && mv -v /tmp/welcome.conf /etc/httpd/conf.d/welcome.conf
---> Using cache
---> 2f5aa0f9c941
Step 5 : COPY etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf
---> Using cache
---> 7ce69eebc05c
Step 6 : COPY etc/httpd/conf.d/sigadoc.conf /etc/httpd/conf.d/sigadoc.conf
---> Using cache
---> 2e4872da39ac
Step 7 : COPY etc/httpd/conf.d/sigarh.conf /etc/httpd/conf.d/sigarh.conf
---> Using cache
---> 611e90d50d3e
Step 8 : COPY etc/httpd/conf.d/security.conf /etc/httpd/conf.d/security.conf
---> Using cache
---> b1674ebd0394
Step 9 : EXPOSE 80 443
---> Using cache
---> 799d014c4692
Step 10 : ENTRYPOINT /usr/sbin/httpd -D FOREGROUND -D SSL
---> Using cache
---> e063e01a6900 Successfully built e063e01a6900

Successfully built image siga/webserver:build-00009!!!
Image siga/webserver:build-00009 tagged as siga/webserver:latest
```
---
###Executando uma imagem específica de um ambiente

É possível iniciar um dos ambientes por vez do serviço Siga, diferentemente de quando é utilizado o comando `sigaDocker start` que inicializa ambos os ambientes simultaneamente.

Através do comando `sigaDocker run` é possível especificar qual ambiente deve ser iniciado.
```
# sudo sigaDocker run app
Iniciando ambiente SIGA APP...OK
```
Por padrão, o _script_ sigaDocker inicia um contêiner com a imagem do ambiente selecionado que possui o _tag_ `latest`.
Entretanto, é possível também especificar qual versão da imagem deve ser iniciada, informando o _build number_.
```
# sigaDocker run web 00006
Iniciando ambiente SIGA WEB...OK
```
---
###Removendo um contêiner

Para remover um contêiner, basta executar o comando `sigaDocker rm` e escolher qual contêiner deve ser removido.

```
# sigaDocker rm

CONTÊINERES REGISTRADOS NO SISTEMA
==================================

CONTAINER ID  IMAGE                       COMMAND             CREATED       STATUS       PORTS                                    NAMES
f91ce747220b  siga/webserver:build-00006  "/usr/sbin/httpd -D 3 seconds ago Up 2 seconds 0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp siga-webserver

Digite o(s) CONTAINER(S) ID(S) que deseja remover (Q = Quit): f91ce747220b

Contêiner ba1b5a681182 removido com sucesso!
```
---
###Removendo uma imagem

Para remover uma imagem Docker do ambiente SIGA utilize o comando `sigaDocker rmi`, indicando o ambiente do qual deseja excluir a imagem.
```
# sigaDocker rmi web

IMAGENS REGISTRADAS NO SISTEMA LOCAL
====================================

REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
siga/webserver      build-00002         e03074f81a0d        13 minutes ago      229.6 MB
siga/webserver      build-00001         449c91ddb671        8 weeks ago         357.9 MB
siga/webserver      latest              449c91ddb671        8 weeks ago         357.9 MB

Digite o TAG da(s) imagem(ns) que deseja remover (Q = Quit): build-00002
Removendo imagem siga/webserver:build-00002...OK
Imagem siga/webserver:build-00002 removida com sucesso!
```
---