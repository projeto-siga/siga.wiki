# Esta página define uma sequência básica de como inserir atualizações no código fonte do projeto SIGA.

# Introdução

Para definir um processo de trabalho padrão para a atualização de código fonte entre os desenvolvedores, foram definidas as sequências abaixo.


# Sequência

## Se você tem acesso de escrita no repositório principal

1. Verifique se existe uma solicitação existente para a alteração de código a ser realizada. Caso não exista, abra uma nova solicitação.
1. Faça um fetch para atualizar a referência remota;
1. Crie um branch com o nome {{{"branch_<Número da Solicitação>"}}};
1. Faça o checkout do branch criado;
1. Realize as alterações de código necessárias;
1. Faça o commit das alterações no seu repositório local;
1. Faça novamente um fetch para atualizar a referência remota;
1. Faça um merge do branch "master" do seu repositório local com o branch que você criou;
1. Faça um push na referência remota para disponibilizar as suas alterações para os outros desenvolvedores;

## Se você **NÃO** tem acesso de escrita no repositório principal

1. Faça um clone do repositório, caso ainda não tenha feito.
1. Verifique se existe uma solicitação existente para a alteração de código a ser realizada. Caso não exista, abra uma nova solicitação.
1. Crie um branch com o nome {{{"branch_<Número da Solicitação>"}}};
1. Realize as alterações de código necessárias;
1. Faça o commit das alterações no seu repositório local;
1. Faça um push na referência remota para disponibilizar seu branch alterações aos mantenedores do repositório principal;
1. Solicite um pedido de revisão de código aos mantenedores do repositório principal;