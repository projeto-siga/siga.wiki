# Explica os efeitos da criação/troca de senha.

# Introdução

O SIGA possui as funções que permitem que os usuários criem ou alterem suas senhas. Cada função que manipula a senha tem uma regra e causa alguns efeitos como envio de e-mails ou trocas de senha no Active Directory, quando for o caso. 


# Detalhes

O SIGA possui as seguintes regras relativas às senhas:

<table border="1">
<th colspan="6">Regras para troca de senha
</th>
<tr>
<td/>
<td colspan="2" align="center" bgcolor="#A0A0A0">Esqueci minha senha</td>
<td colspan="2" align="center">Sou novo usuário</td>
<td align="center">Trocar Senha</td>
</tr>
<tr>
<td/>
<td align="center">Método 1</td>
<td align="center">Método 2</td>
<td align="center">Método 1</td>
<td align="center">Método 2</td>
<td/>
</tr>


<tr>

<td>Integrado ao AD</td>

<td>
1) Gera nova senha<br/>
2) Envia e-mail com senha<br/>
3) Altera apenas a senha do SIGA<br/>
</td>

<td>
1) Verifica se pessoas podem alterar a senha<br/>
2) Altera apenas a senha do SIGA<br/>
3) Envia e-mail informando quem trocou a senha do usuário<br/>
</td>

<td>
1) Cria uma nova identidade<br/>
2) Marca a senha da identidade para sincronismo com AD<br/>
3) A senha é definida pelo usuário (não é gerada automaticamente)<br/>
4) Envia e-mail com senha ao usuário<br/>
5) Exibe mensagem na tela informando que a senha do AD foi alterada<br/>
</td>

<td>
1) Verifica se pessoas podem incluir novo usuário<br/>
2) Marca a senha da identidade para sincronismo com AD<br/>
3) A senha é definida pelos usuários (não é gerada automaticamente)<br/>
4) Envia e-mail ao usuário informando os participantes da criação da senha<br/>
5) Exibe mensagem na tela informando que a senha do AD foi alterada<br/>
</td>

<td>
1) Verifica se é a própria pessoa ou se possui permissão para definir senha<br/>
2) Define senha do SIGA<br/>
3) Se checkbox marcado, define a senha do AD<br/>

</td>

</tr>

<tr>

<td>Não Integrado ao AD</td>

<td>
1) Gera nova senha<br/>
2) Envia e-mail com senha<br/>
3) Altera apenas a senha do SIGA<br/>
</td>

<td>
1) Verifica se pessoas podem alterar a senha<br/>
2) Altera apenas a senha do SIGA<br/>
3) Envia e-mail informando quem trocou a senha do usuário<br/>
</td>

<td>
1) Gera nova senha<br/>
2) Cria nova identidade<br/>
3) Não marca senha para sincronismo com AD<br/>
4) Envia e-mail informando a senha gerada<br/>
</td>

<td>
1) Verifica se pessoas podem incluir novo usuário<br/>
2) A senha é definida pelos usuários (não é gerada automaticamente)<br/>
3) Não marca senha para sincronismo com AD<br/>
4) Envia e-mail ao usuário informando os participantes da criação<br/>
</td>

<td>
1) Verifica se é a própria pessoa ou se possui permissão para definir senha<br/>
2) Define senha do SIGA

</td>
</tr>
</table>