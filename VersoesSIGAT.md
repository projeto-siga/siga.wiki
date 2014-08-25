## Descreve as versões disponibilizadas na sigat (homologação).

## Introdução

Esta página lista as principais características das versões de homologação - SIGAT.

Versões futuras

Versão release-3.9.2 (27/08/2014)

-Siga-Doc: Ajuste nas marcas do documento transferido com data de retorno programada para o mesmo dia. Se a transferência de retorno não for realizada até o final do dia, só começa a mostrar que a devolução está fora do prazo no dia seguinte, através da adição das marcas "A devolver (Fora do prazo)" e "Aguardando devolução (Fora do prazo)" ao documento. 

Versão release-3.9.1 (20/08/2014)

- Siga-Doc: Mudanças na página de exibição simplificada de documentos. Por enquanto, para acessar essa página, é necessário substituir a palavra *exibir*, na URL, por *exibirNovo*, respeitando o N maiúsculo; ex.: *http://sigat.jfrj.jus.br/sigaex/expediente/doc/exibirNovo.action?sigla=JFRJ-MEM-2014%2F00248*):
- Exibição gráfica da tramitação do documento (visto que não são mais exibidas as transferências no histórico)
- Exibição gráfica dos documentos relacionados (vinculados, filhos, apensos, etc); deixam de ser exibidas a lista de documentos filhos e a de apensos
- Lista com todos os volumes/vias do documento e as marcas de cada um(a)
- Lista com as pendências do documento (anexos e despachos não assinados, expedientes filhos não juntados)
- Lista com os perfis vinculados ao documento (gestores, interessados, etc)
- Alteração na posição da informação sobre o cadastrante do documento - passa a ficar junto do De e do Para
- Alteração na posição da informação sobre o nível de acesso - passa a ficar num tópico separado do quadro lateral direito
- Exibição das movimentações do histórico em cores

- SIGA-DOC: Alteração para listar substiuições futuras.

- SIGA-DOC: Otimização na funcionalidade Transferência em lote.

Versão release-3.9.0 (13/08/2014)

- SIGA-DOC: Inclusão de nova funcionalidade de transferência com data de retorno programada. Ao realizar transferência, tem-se a possibilidade de informar um data para a devolução do documento. Quando uma lotação transferir um documento com data de retorno, serão adiconadas duas marcas ao documento: "Aguardando devolução" para a lotação que transferiu e "A devolver" para a lotação que vai receber o documento. Caso o documento não seja devolvido na data programada, a marca "Aguardando devolução" irá mudar para "Aguardando devolução (Fora do prazo)" e "A devolver" irá mudar para "A devolver (Fora do prazo)". (Comitê Gestor)
- SIGA-DOC: Mudança na ordem em que a situação dos expedientes e dos procesos é exibida na página inicial do Siga-doc.
- SIGA-DOC: Criação de nova coluna (ORD_MARCADOR) na tabela CP_MARCADOR e inserção de valores para este campo.
- SIGA-DOC: No quadro resumo da tela do documento exibe o número do boletim interno que o documento foi publicado e no caso do boletim interno exibe os documentos que foram publicados.
- SIGA-GI: Inclui configurações para definir quem pode inserir e-mails ou fórmulas nos grupos de distribuição manual (para evitar erros na geração de contatos)
- SIGA-DOC: Define um nível mínimo de enquadramento para o plano de classificação documental.
Nível mínimo de enquadramento (opcional):
 siga.ex.classificacao.nivel.minimo.de.enquadramento = 4
  
Versão release-3.8.1 (06/08/2014)

- SIGA-GC: substituição do editor de texto por um editor html
- SIGA-DOC: Cria descrição do documento automaticamente, quando configurado no modelo
- SIGA-DOC: Alteração no método duplicar para chamar novo método de acessar documento podeAcessarDocumento()
- SIGA-DOC: Alteração para enviar mensagem explicativa quando o usuário está com data fim preenchida.

Versão release-3.8.0 (30/07/2014)

- SIGA-WF: Acerta layout da tela de administração do SIGA-WF para IE9
- SIGA-DOC: Inclusão do atributo "lazy=false" nas propriedades ExFormaDocumento
- SIGA-DOC: Tela para consulta e cadastro de Tipo Documental (ExFormaDocumento)
- SIGA-DOC: Método que formata CNPJ
- SIGA-DOC: Corrige problema na tela de cadastro de modelo quando o idMod era null
- SIGA-GI: alteração para que o nome do serviço seja customizado na página de acesso a serviços. Acrescentando script do banco para criação das labels dos serviços sincronizáveis. E desabilitando colunas para novos serviços (alterações estruturais não visíveis para o usuário).
- SIGA-DOC: Alteração no método podeAcessarDocumento() para incluir configuração de acessar qualquer documento.

Versão release-3.7.1 (23/07/2014)

- SIGA-GI: verificação de lotação gestora não informada
- SIGA-DOC: disponibilizada página que exibe informações sobre pessoas ou lotações (Comitê Gestor).
- SIGA-DOC: possibilidade de fazer busca "rápida" (localizada no topo do lado direito) para encontrar uma lotação ou pessoa. Para localizar uma pessoa ou lotação do mesmo órgão do usuário logado, basta digitar a sigla da lotação (Ex.: SESIA) ou a matrícula do magistrado/servidor. Caso a lotação ou pessoa seja de outro órgão é necessário digitar a sigla do órgão junto (Ex: CFSTI, T2STI para usuário logados pela JFRJ).
  
Versão release-3.7.0 (17/07/2014)

- SIGA-DOC: Possibilitar que pessoas externas à JF assinem anexos (Comitê Gestor)
- SIGA-DOC: Permite criar, editar ou excluir configurações específicas de um modelo na própria tela de edição do modelo.
- SIGA-DOC: Verifica na hora de finalizar um documento se o subscritor tem permissão de assinar aquele tipo de documento (Demandas ISSX).
- Demandas ISSX (alterações estruturais não visíveis para o usuário)
- Correção erro: Cannot append null value

Versão 3.6.3-rc (10/07/2014)

- SIGA-DOC: Correção método de acesso de documento para subscritor, cossignatários e perfis vinculados.
- SIGA-DOC: Cria coluna Id_ORGAO_OBJETO para informar para qual órgão o usuário tem permissão de acessar todos os documentos.
- SIGA-WF: Novo design de mapa de processos e webservices de integração com o SIGA-DOC.
- SIGA-DOC: Alteração no DOCTYPE, em todos os JSPs

Versão 3.6.2-rc (01/07/2014)

- SIGA-DOC: Url para nova exibição de documentos. Ex: http://sigat.jfrj.jus.br/sigaex/expediente/doc/exibirNovo.action?sigla=JFRJ-MEM-2014%2F00248
- SIGA-DOC: Resolve problema do nome do cadastrante no resumo do documento.
- SIGA-DOC: Nova tela de exibição de documentos.
- SIGA-DOC: Corrige lista de classificações
- SIGA-DOC: Tela de arquivamento corrente em lote passa a mostrar geral do processo, em vez do volume
- SIGA-DOC: Correção para buscar o modelo atual no histórico da tabela ExModelo

Versão 3.6.1-rc (24/06/2014)
   
- SIGA-DOC:alteração da quantidade de documentos que são exibidos  após pesquisa de documentos (de 10 para 50)
- SIGAPP: 2014.0.6
- Siga-Doc: impedindo que haja vias fechadas apontando para classificacao aberta
- Siga-Doc - apenas refatoracao: encerramento muda para arquivamento corrente
- SIGA: Ao despachar, abrir uma nova tela, mantendo a principal aberta. (Comitê Gestor)
- SIGA: Abrir anexo em janela separada por default. (Comitê Gestor)
- SIGAPP: 2014.0.5
- Corrige método para incluir que na pesquisa a opção de somente modelo ativo. Esse método foi alterado por erro na versão anterior.