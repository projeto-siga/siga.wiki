# Informações relevantes para desenvolvedores.

# Desenvolvimento do SIGA

O Desenvolvimento do SIGA é coordenado pela Seção Judiciário do Rio de Janeiro. Esta página reúne as informações necessárias para que os desenvolvedores possam iniciar suas atividades no projeto.

Para ver todos os arquivos de ajuda disponíveis, clique [aqui](http://code.google.com/p/projeto-siga/w/list)


# Início Rápido

Para iniciar o desenvolvimento do SIGA você precisa dos seguintes softwares:
- IDE baseado no Eclipse
- [Plugin do git](DocumentacaoDesenvolvedor#Instalando_plugin_do_git)
- JBoss 4.2.2 GA
- Banco de dados Oracle

Os seguintes passos devem ser realizados para executar o SIGA no ambiente de desenvolvimento:

1. [Importar](DocumentacaoDesenvolvedor#Importando_do_Git) os [projetos do SIGA](ProjetosSIGA) para a sua máquina
1. Configurar o Eclipse para utilizar o JBoss


# Importando do Git

 Se você nunca usou o git leia o [[Resumo Git|resumo sobre o Git]].

 Para fazer a importação, certifique-se que seu eclipse possui o [plugin EGit  instalado.](DocumentacaoDesenvolvedor#Instalando_plugin_do_git)

## Git do repositório de código aberto

1. Inicie um novo workspace no eclipse _{{{(C:\Trabalhos\Workspaces\<nome_do_workspace>)}}}_.
1. Clique no menu "File>Import..."
1. Localize e selecione "Projects from Git"
1. Clique em "Next"
1. Selecione URI e clique em "Next"
1. Digite em URI: {{{https://code.google.com/p/projeto-siga/}}}
1. Digite em User: {{{o seu e-mail do gmail}}}
1. Digite em Password: {{{sua senha do gmail}}}
1. Clique em Next
1. Marque o branch "master" e clique em "Next"
1. Em "Directory" digite C:\Trabalhos\Repositorios\{{{_git_google}}}
1. Defina o "Initial branch:" como "master"
1. Em "Remote name:" digite {{{origin}}}
1. Clique em Next
1. Clique em "Finish"
1. Aguarde o repositório ser clonado
1. Selecione os projetos e clique em "Next"
1. Deixe marcada a opção "Import existing projects" e clique em "Next"
1. Marque todos os projetos e clique em "Finish"
  
  Pronto! Você tem uma cópia do repositório do SIGA na sua máquina e esta cópia fica no diretório C:\Trabalhos\Repositorios\{{{_git_google}}}
  
**Observação:** Não é recomendável você fazer o clone do repositório do GIT para o mesmo diretório onde fica armazenado o workspace do eclipse. Se você fizer isso, você poderá acidentalmente enviar para o repositório informações que são específicas do ambiente de desenvolvimento e não do sistema.


# Instalando plugin do git

1. No eclipse, clique no menu "Help>Install new software..."
1. Clique no botão "Add..."
1. Digite em "Name:" a palavra "EGit"
1. Digite em "Location:" o endereço http://www.jgit.org/updates/
1. Clique no botão "OK"
1. Aparecerão no quadro os itens "Eclipse Git Team Provider" e "JGit"
1. Marque os dois itens
1. Expanda o item "Eclipse Git Team Provider" e desmarque "EGit Mylyn" (a não ser que voce tenha certeza que o Mylyn está instalado, caso contrário a instalação dá erro).
1. Clique em Next
  
**Observação:** Se ocorrer algum erro para fazer o download do plugin, [altere as configuração de rede do eclipse](DocumentacaoDesenvolvedor#Configurando_a_rede_do_eclipse).

# Configurando a rede do eclipse

Para fazer o eclispe usar as configuração do navegador:

1. Clique no menu "Window>Preferences"
1. Selecione "General>Network Connections"
1. Defina "Action Provider" como "Native"
1. Clique no botão "OK"

# Como proceder para enviar uma correção de bug ou nova funcionalidade ao projeto SIGA?

Se você pretende atuar enviando códigos ao projeto SIGA, você precisa [fazer um clone do projeto SIGA](ClonarOProjetoSIGA) no próprio servidor do google. Esse repositório clone permite que você relize operações de push para disponibilizar seu código, da mesma forma que os mantenedores fazem no repositório oficial.

## E depois que meu código estiver no repositório clone?

Entre em contato através do [grupo do projeto](http://groups.google.com/group/projeto-siga) e informe sobre suas alterações. Os mantenedores do repositório avaliarão o código e, caso possível, seu código será integrado ao repositório oficial.

# Mais informações

[Fazendo deploy dos projetos](DeployPassoAPasso#)

[Importação do XML](http://code.google.com/p/projeto-siga/wiki/ImportacaoXML)

[Procedimento de como fazer atualização de código-fonte](CodificandoSolicitacoes#) 

[Instalando o BouncyCastle](BouncyCastle#)

[Lista de erros conhecidos](ErrosConhecidos#)