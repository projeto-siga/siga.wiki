
## Novas funcionalidades - 10.2.6

### Melhoria na tela de Acompanhamento e Autenticação de Protocolo para possibilitar a visualização informações pertinentes ao documento de forma resumida

### Nova configuração tem o objetivo de exibir em campo de pesquisa o objeto [órgão(s), lotação(s), pessoa(s)]  . O objeto preenchido no cadastro de configuração não aparecerá na lista da combo. O padrão é pode. Implementado somente para limitar órgão na combo de pesquisa avançada. 

### Solicitação para criar uma regra onde o sistema permita que os “usuários distintos” inclusos como Cossignatários ou Responsáveis pela Assinatura, possam visualizar o “Documento Composto (completo)”mesmo antes de assinar o item documental.

Alguns usuários não assinam um item documental incluso a um documento composto quando não sabem qual o teor do documento.
O cenário esperado é que libere o acesso ao pai e todos os filhos abaixo dele.
Precisa de uma definição de acesso na raiz para ganhar acesso a todos.
Toda árvore que estiver pendurada no Pai vai ter acesso.
Regras

Uma vez que o item documental for assinado, devem ser aplicadas as regras de nível de acesso já existentes no sistema. Desta forma não haverá problemas com sigilo;

No caso de um usuário ser adicionado como subsrcritor do item documental e futuramente for removido ou substituído, esse usuário deverá ter acesso ao composto “somente durante o período em que esteve como subscritor do item documental”;

Uma vez implementado o requisito, é importante nunca disponibilizarmos um forma de ser elaborado um documento vinculado a um composto por um usuário que não tenha acesso ao respectivo principal, de forma evitar que o nível de sigilo do documento possa ser burlado;

Deverá ser implementado uma configuração que habilita ou desabilita o cadastro de configuração para Usuários, Unidade e Órgão.

Obs.: Default é “Não pode” para São Paulo.

## Correções