# Dicas sobre o uso do git.

# Introdução

Este documento reúne algumas dicas sobre o git


# Dicas

- Antes de fazer um merge:
- Faça um commit de todas as alterações no seu branch para que nada seja perdido;
- Clique com o botão direito em qualquer projeto;
- Clique em Team/Commit..
- Selecione os seus arquivos, dê uma descrição e clique em commit
	  
- Faça um Team/Remote/Fetch From.../Next/Finish. (se o seu plugin for o mais atual, o eclipse faz isso automaticamente ao fazer um merge);
	
- Em caso de conflito durante o merge:
- Para voltar ao estado anterior (antes do merge),
- Clique com o botão direito em qualquer projeto
- Clique em Team/Reset
- Selecione o seu branch
- Marque a opção "Hard" e clique em RESET (se der erro, tente mais de uma vez, pois o plugin do eclipse às vezes dá erros estranhos)
	  
# Linha de comando

O plugin do eclipse para o git é um pouco instável, podendo ocorrer erros imprevisíveis e fora do comum. Se ocorrer um erro inesperado, uma alternativa é recorrer à linha de comando.
  
- Instalando o Portable git
- Façam o download do [PortableGit ](http://code.google.com/p/msysgit/downloads/detail?name=PortableGit-1.7.11-preview20120710.7z&can=2&q=)
- Descompactem no caminho C:\Desenvolvimento
- Configurem a variável PATH do sistema operacional para C:\Desenvolvimento\<caminho do git>\bin



- Para usar o git, vá até o diretório do seu repositório (via linha de comando)
     Ex: {{{cd C:\Trabalhos\Repositorios\_git_google}}}
	 
- Para ver o status do projeto (se há conflitos, etc) digite:
        {{{ git status}}}
- Para ver os branches {{{(o branch com * é o atual)}}}
        {{{ git branch}}}
- Para mudar de branch
        {{{ git checkout <nome_do_branch> }}}
- Para fazer um merge
        {{{git merge <nome_do_branch>}}} (traz o conteúdo para o branch atual)
- Para fazer um merge do Google para seu branch local
        {{{git merge origin/master}}}
- Para ver os comando do git
        {{{git help ou git <nome_do_comando> help}}}