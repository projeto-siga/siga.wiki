# Descreve o processo de liberação de versões.

<font color="red" size="5"><b>Atenção!<br> </br></b></font> <font color="red" size="4">Este documento ainda não é válido e está sendo elaborado. Desconsidere o seu conteúdo!</font>





# Introdução

Este documento visa orientar os desenvolvedores no momento de colocar uma versão do siga em produção de modo que haja um controle de versão definido.

 
## Quando uma versão está prestes a entrar em produção. O que fazer?

Quando estamos prontos para liberar uma versão, criamos um branch abaixo de "/releases" (ex: "/releases/1.5") partindo do branch "master" com o propósito de correção de bugs relacionados à versão a ser liberada. O desenvolvimento de novas características continua no branch "master".

## E após entrar em produção. Como proceder?

Assim que a versão entrar em produção, é importante marcar a versão com uma "tag" (ex: "/tags/1.5.0") para que se saiba exatamente qual versão foi feita deploy no servidor.

No git, via eclipse, quando é criado um branch ou tag, todos os projetos são colocados são incluídos no branch ou tag (não se trabalha com um projeto em branches diferentes ao mesmo tempo)