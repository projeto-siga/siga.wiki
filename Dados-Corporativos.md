# Introdução

A transferência de dados entre o Siga e um sistema qualquer de RH é realizada através de um arquivo XML, com um formato específico para essa transferência. 

O arquivo de transferência sempre carrega a totalidade dos dados existentes no momento da transferência, na situação em que se encontram. Mesmo se não houver nenhuma alteração na informação, ela é enviada. No caso de alguma exclusão, o dado ou registro excluído não é enviado. Nos casos em que há alteração de alguma espécie, o dado ou registro enviado é apenas o alterado. A disposição básica do arquivo é a seguinte:

Primeira linha: obrigatoriamente o conteúdo abaixo.
```XML
<?xml version="1.0" encoding="ISO-8859-1"?>
```

Elemento ‘base’: O elemento raiz do XML é o elemento ‘base’, contém a especificação do “órgão usuário”, que é um órgão interno da  instituição a qual se deseja separar dos demais para fins administrativos. 
```XML
   <base orgao="ZZ">
```

Abaixo do elemento ‘base’ são encontrados os seguites elementos:

* **cargos**: cargos existentes no órgão/empresa em questão
  * **cargo**: dados de cada cargo
* **funcoes**: funções exercidas no órgão
  * **funcao**: dados de cada função
* **orgaos**: órgãos externos e outras empresas que se relacionam com o órgão
  * **orgao**: dados de cada órgão externo
* **lotacoes**: lotações funcionais, unidades ou setores do órgão
  * **lotacao**: dados de cada lotação
* **pessoas**: pessoas lotadas no órgão
  * **pessoa**: dados de cada pessoa vinculada ao órgão 
    * **papel** dados sobre cada papel que determinada pessoa desempenha no órgão. uma mesma pessoa pode desempenhar vários papéis. A informação do papel é opcional

Segue abaixo um exemplo da estrutura do arquivo XML:

```XML
<?xml version="1.0" encoding="ISO-8859-1"?>
<base orgaoUsuario="ZZ">
	<cargos>
		<cargo nome="ANALISTA JUDICIARIO" id="240001"/>
	</cargos>
	<funcoes>
		<funcao nome="ASSISTENTE I" id="3"/>
	</funcoes>
	<lotacoes>
		<lotacao nome="DESENVOLVIMENTO" id="8631" idPai="8630" sigla="DESENV" /> 
		<lotacao nome="SECRETARIA DE INFORMÁTICA" id="8630" idPai="" sigla="INFO" /> 
	</lotacoes>
	<pessoas>
		<pessoa nome="ANGELICA" id="148238" funcaoConfianca="" email="angelica@teste.com.br" lotacao="8631" situacao="1" cargo="240001" matricula="32017" grauInstrucao="" tipoSanguineo="A+" naturalidade="SC" nacionalidade="BRASILEIRA" dtNascimento="17091976" sexo="F" cpf="11111111111" rua="" bairro="" cidade="" uf="" cep="" dtInicioExercicio="" atoNomeacao="" dtNomeacao="" dtAtoPublicacao="" dtPosse="" padraoReferencia="" rg="12345678-9" rgOrgao="DIC" rgUf="" rgDtExp="02072008" estCivil="" sigla="AHP" tipo="" />
	</pessoas>
</base>
```


## ATRIBUTOS

Cada um dos TAG cujo nome está no singular, a partir do TAG ‘base’, possui uma série de atributos XML que correspondem aos atributos da entidade correspondente ao TAG a ser transferida.

### base

* **rgaoUsuario**: Atributo que contém a sigla do órgão do usuário. 
* **dataHora**: Atributo que contém a data e hora da geração do arquivo. Formato:  "DD/MM/YYYY HH:MI:SS"
* **versao**: Atributo que contém oúmero da versão do XML. Tamanho máximo de 3 caracteres. 
* **aditionalEmails**: Atributo que contém uma lista de endereços de e-mails separados por vírgula, para envido de e-mails para enderços que não constam do arquivo de configuração. Formato: “a@b, c@d, e@f”

Ex: <base orgaoUsuario="TT" dataHora="01/02/2011 15:53:13" versao="2"  aditionalEmails=”abc@jfrj.jus.br,def@jfrj.jus.br” >   
Atributos do TAG ‘cargo’
* **id**: atributo que contém o código identificador numérico do cargo no sistema de origem. Único.
* **nome**: atributo que contém o nome do cargo.	Tamanho máximo de 100 caracteres.
* **sigla**: atributo que contém a sigla do cargo. Tamanho máximo de 30 caracteres. Único.

Ex:  <cargo id="2015" nome="ANALISTA JUDICIARIO/ANALISE DE SISTEMAS"  sigla="AAS”/>

Atributos do TAG ‘funcao’
‘id’ – atributo que contém o código identificador numérico da função no sistema de origem. Único.
‘nome’ – atributo que contém o nome da função. Tamanho máximo de 100 caracteres.
‘sigla’ - atributo que contém a sigla da função. Tamanho máximo de 30 caracteres. Único.

Ex: <funcao id="10" nome="DIRETOR DE SUBSECRETARIA" sigla=”DSS” />

Atributos do TAG ‘orgao’
‘id’ – atributo que contém o código identificador numérico do órgão no sistema de origem. Obrigatório. Único.
‘nome’ – atributo que contém o nome do órgão. Tamanho máximo de 256 caracteres alfanuméricos. Obrigatório.
‘sigla’ - atributo que contém a sigla do órgão. Tamanho máximo de 30 caracteres alfanuméricos. Obrigatório. Único.

Ex: <orgao id="316" nome="Fundação Getúlio Vargas" sigla="FGV" />
Atributos do TAG ‘lotacao’
‘id’ – atributo que contém o código identificador numérico da lotação no sistema de origem. Obrigatório. Único.
‘nome’ – atributo que contém o nome da lotação. Tamanho máximo de 120 caracteres alfanuméricos. Obrigatório.
‘sigla’ - atributo que contém a sigla do órgão. Tamanho máximo de 20 caracteres alfanuméricos. Obrigatório. Único. 
‘idPai’ - atributo que contém o código identificador numérico da lotação superior no sistema de origem. Não Obrigatório.
‘tipoLotação’ – atributo que contém a DESCRIÇÃO do tipo de lotação. Tamanho máximo de 200 caracteres  alfanuméricos. Obrigatório.

Ex: <lotacao id=" 625" 
	nome=" Coordenadoria de Sistemas de Informação" 
	sigla=" CSIS" 
	idPai=""
	tipoLotacao="Unidade da Administração"
	/>

Atributos do TAG ‘pessoa’
‘id’ – atributo que contém o código identificador numérico da pessoa no sistema de origem. Obrigatório. Único para quando o atributo ‘situacao’ contiver o valor “1”.
‘cpf’ – atributo que contém o CPF da pessoa, que normalmente é o ‘id’ no sistema de origem. Tamanho: 11 caracteres numéricos. Obrigatório. Único para quando o atributo ‘situacao’ contiver o valor “1”.
‘nome’ – atributo que contém o nome da pessoa. Tamanho máximo de 60 caracteres alfanuméricos. Obrigatório.
‘sexo’ - atributo que contém o sexo da pessoa. ‘F’ ou ‘M’. Obrigatório.
‘dtNascimento’ - atributo que contém a data de nascimento da pessoa. Formato: ‘DDMMYYYY’. Obrigatório.
‘nacionalidade’ – atributo que contém a descrição da nacionalidade da pessoa. Tamanho máximo de 60 caracteres alfanuméricos. Obrigatório.
‘rua’ – atributo que contém o logradouro, numero e complemento do enderço da pessoa. Tamanho máximo de 100 caracteres alfanuméricos. Obrigatório.
‘bairro’ – Atributo que contém o bairro do endereço da pessoa. Tamanho máximo de 50 caracteres alfanuméricos. Obrigatório.
‘cidade’ – Atributo que contém a cidade do endereço da pessoa. Tamanho máximo de 30 caracteres alfanuméricos. Obrigatório.
‘uf’ – Atributo que contém a UF do endereço da pessoa. Tamanho de 2 caracteres alfanuméricos. Obrigatório.
‘cep’ - Atributo que contém o CEP do endereço da pessoa. Tamanho de 8 caracteres numéricos. Obrigatório.
‘telefone’ - Atributo que contém o telefone da pessoa. Tamanho máximo de 30 caracteres alfanuméricos. Obrigatório.
‘naturalidade’ – Atributo que contém a naturalidade da pessoa. Tamanho máximo de 60 caracteres alfanuméricos. Obrigatório.
‘tipoSanguineo’ - Atributo que contém o tipo sanguíneo da pessoa. Tamanho de 3 caracteres alfanuméricos. Obrigatório.
‘grauInstrucao’ - Atributo que contém a descrição do grau de instrução da pessoa. Tamanho máximo de 50 caracteres alfanuméricos. Obrigatório.
‘matricula’ - Atributo que contém a matrícula da pessoa. Tamanho máximo de 8 caracteres numéricos. Obrigatório. Único.
‘dtInicioExercicio’ - Atributo que contém a data de início de exercício da pessoa. Formato: ‘DDMMYYYY’.
‘atoNomeacao’  - Atributo que contém o número do ato de nomeação da pessoa. Tamanho máximo de 50 caracteres alfanuméricos. Obrigatório.
‘dtNomeacao’ – Atributo que contém a data de nomeação da pessoa. Formato: ‘DDMMYYYY’.
‘dtAtoPublicacao’ - Atributo que contém a data de publicação da nomeação da pessoa. Formato: ‘DDMMYYYY’.
‘dtPosse’ - Atributo que contém a data de posse da pessoa. Formato: ‘DDMMYYYY’.
‘cargo’ – Atributo que contém o ‘id’ do cargo, atributo existente em um TAG ‘cargo’. Tamanho máximo de 10  caracteres numéricos. Obrigatório.
‘padraoReferencia’ - Atributo que contém a composição da classe com o nível do cargo e com o nível dentro do cargo. Os elementos desta composição vêm separados por ‘-‘ (traço). Tamanho máximo de 16  caracteres alfanuméricos. Obrigatório.
‘situacao’ – Atributo que possui o código  da situação funcional (id na tabela da entidade) da pessoa.  Tamanho máximo de 5  caracteres numéricos. Obrigatório.
‘lotacao’ – Atributo que possui o identificador da lotação de uma pessoa, existente em um TAG ‘lotacao’. Tamanho máximo de 5 caracteres numéricos. Obrigatório.
‘rg’ - Atributo que possui o número do RG de uma pessoa.  Tamanho máximo de 20 caracteres alfanuméricos. Obrigatório.
‘rgOrgao’ - Atributo que possui a descrição do órgão expedidor do RG da pessoa. Tamanho máximo de 50 caracteres alfanuméricos. Obrigatório.
‘rgUf’ – Atributo que possui a sigla da unidade da Federação do órgão emissor do RG da pessoa. Tamanho de 2 caracteres. Obrigatório.
‘rgDtExp – Atributo que possui a data de expedição do RG da pessoa. Formato: ‘DDMMYYYY’.
‘estCivil’ – Atributo que possui o código do estado civil da pessoa. Tamanho máximo de 22 caracteres numéricos. Obrigatório.
‘sigla’ – Atributo que possui a sigla da  pessoa. Tamanho máximo de 10 caracteres alfanuméricos. Obrigatório. Único.
‘email’ – Atributo que possui o endereço de e-mail da pessoa. Tamanho máximo de 60 caracteres alfanuméricos. Obrigatório.
‘funcaoConfianca’ – Atributo que contém o ‘id’ da função da pessoa, atributo existente em um TAG ‘funcao’. Tamanho máximo de 10  caracteres numéricos.
‘tipo’ – Atributo que contém a descrição do tipo de pessoa.  Tamanho de 60 caracteres alfanuméricos. Obrigatório.



Ex : <pessoa id="22222222222" cpf="22222222222" nome="CARLOS JOSE MANOEL" sexo="M"     dtNascimento="02111966"  nacionalidade="BRASILEIRA" rua="Av. Presidente Vargas" bairro="CENTRO" cidade="RIO DE JANEIRO" uf="RJ" cep="20000000" telefone="222-2222" naturalidade="" tipoSanguineo="O+" grauInstrucao="SUPERIOR COMPLETO" matricula="64262" dtInicioExercicio="14121972" atoNomeacao="000" dtNomeacao="14121972" dtAtoPublicacao="" dtPosse="14121972" cargo="46" padraoReferencia="C-NS-15" situacao="1" lotacao="1410000000000" rg="0120123456" rgOrgao="IFP" rgUf="RJ" rgDtExp="01021982" estCivil="1" sigla="CJM" email="mano@jfrj.gov.br" funcaoConfianca="90" >  
	<papel> ... </papel>
	...
</pessoa>
	 
			 
Atributos do TAG ‘papel’
‘id’ – atributo que contém o código identificador numérico do papel da pessoa no sistema de origem. Obrigatório. Único.
‘tipo’ –  atributo que contém a descrição do tipo de papel da pessoa. Tamanho de 60 caracteres alfanuméricos. Obrigatório.
‘cargo’ - Atributo que contém o ‘id’ do cargo, atributo existente em um TAG ‘cargo’. Tamanho máximo de 10  caracteres numéricos. Obrigatório.
‘funcaoConfianca’ - Atributo que contém o ‘id’ da função do papel da pessoa, atributo existente em um TAG ‘funcao’. Tamanho máximo de 10  caracteres numéricos. Obrigatório.
‘lotacao’ - Atributo que possui o identificador da lotação do papel da pessoa, existente em um TAG ‘lotacao’. Tamanho máximo de 5 caracteres numéricos. Obrigatório.

Ex: <papel 	id="4532"    
	tipo="Principal" 
	cargo="8" 
	funcaoConfianca="52" 
	lotacao="1120000000000"
	/>


Nota 1: Os atributos que não são obrigatórios devem existir no TAG, com conteúdo “” . Ex: idPai=”” .
Nota 2: Os atributos que são únicos devem possuir o seu conteúdo apenas em um TAG de mesmo nome. 
Nota 3: todos os campos de nome ‘id’ do XML de importação possuem um tamanho máximo de 256 caracteres.
Nota 4 : Futuramente, os tributos ‘cargo’, ‘funcaoConfianca’ e ‘lotacao’ deixarão de existir no TAG ‘pessoa’ e somente existirão no  TAG ‘papel’.
