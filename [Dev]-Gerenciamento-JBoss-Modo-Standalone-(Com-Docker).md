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

... em elaboração.