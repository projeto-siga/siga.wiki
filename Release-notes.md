10/03/23

- Adicionar tela de protocolo de reclassificação. maiores detalhes em https://github.com/projeto-siga/siga/pull/2313

- Implementação de uma nova alternativa, mais simples, para a criação de modelos de documentos simples baseado em Markdown no Siga-Doc. maiores detalhes em https://github.com/projeto-siga/siga/pull/2315. Documentação em https://github.com/projeto-siga/siga/wiki/Modelos-Simples

# Versão 11.0.2

03/03/23

- Impossibilitando desfazer juntada quando o documento pai estiver arquivado corrente. maiores detalhes em https://github.com/projeto-siga/siga/pull/2309

- Melhorias na funcionalidade de reclassificação em lote. maiores detalhes em https://github.com/projeto-siga/siga/pull/2305

- Adicionado modal de confirmação para sobrestar documento. maiores detalhes em https://github.com/projeto-siga/siga/pull/2304

- Correção de erro ao incluir preenchimento automático na reedição de um TMP. maiores detalhes em https://github.com/projeto-siga/siga/pull/2299

- Alterar atendente do documento desentranhado. maiores detalhes em https://github.com/projeto-siga/siga/pull/2301

- Permitir que as marcas sejam aplicadas em documentos com formatos maiores que A4. maiores detalhes em https://github.com/projeto-siga/siga/pull/2302

16/02/23

- Aumento quantidade documentos por página na reclassificação em lote. Atualmente o sistema permite somente a seleção de 50 documentos por página. Aumentado para 200. maiores detalhes em https://github.com/projeto-siga/siga/pull/2273

- Expandir máscara de classificação para suportar padrão do CONARQ. maiores detalhes em https://github.com/projeto-siga/siga/pull/2283

- Permitir cancelamento de movimentações no painel administrativo - maiores detalhes em https://github.com/projeto-siga/siga/pull/2276

- Correção Bug da assinatura do cossignatário constando como EM EXERCÍCIO - maiores detalhes em https://github.com/projeto-siga/siga/pull/2284

- Permitindo criar documentos sem cadastrante - maiores detalhes em https://github.com/projeto-siga/siga/pull/2285

13/01/23

- Correção para evitar inclusão de marcas duplicadas. maiores detalhes em https://github.com/projeto-siga/siga/pull/2237

- Implementação da definição de perfil em lote. maiores detalhes em https://github.com/projeto-siga/siga/pull/2236

- Melhoria da funcionalidade de Cancelamento de Documento - aumento de situações dos papeis que podem cancelar documentos que ainda estão pendentes de assinatura por um dos cosignatários. Mais detalhes em https://github.com/projeto-siga/siga/pull/2233

- Permitir mudança de siglas de órgão no mesmo padrão das lotações, usuarios com histórico e também inativação de órgãos(que não tenho lotações com pessoas ativas). maiores detalhes em https://github.com/projeto-siga/siga/pull/2227

- Tratamento de duplicidade na inclusão de definição de perfil. maiores detalhes em https://github.com/projeto-siga/siga/pull/2220

- Permissão de inativação de usuários em lotes. maiores detalhes em https://github.com/projeto-siga/siga/pull/2219 

- Correção na inativação de cargos, funções usuários em lotes. maiores detalhes em https://github.com/projeto-siga/siga/pull/2222 

- Permissão de inativação de unidades em lotes com documentos nos status cancelado ou sem efeito obedecida algumas regras negócio do inativar unidade individual. maiores detalhes em https://github.com/projeto-siga/siga/pull/2217

# Versão 11.0.0

25/11/22

- Novo projeto de unit test(siga-rest-test) que cobre testes automáticos na API do sigaex.

- Novo Tipo de Movimentação que se cadastrada uma configuração permite reordenar assinantes do documentos antes que esse documento tenha sido assinado por qualquer um dos subscritores.

11/11/22

- Novo serviço web de sincronização do LDAP com os dados do CORPORATIVO, necessário para estar compatível com mysql. Substitui o antigo siga-cp-sinc-ext.jar

- Implementação de melhoria no código(No ByteCode Enhancement) para otimização de recuperação de dados em tabelas. 

- Correção de problema de NULLPOINTEXCEPTION ao tramitar documento quando módulo de notificação por email era ativado para usuário poder customizar as notificações que ele pode escolher não receber do SigaDOC.

21/10/22  
- Interceptação de todos os requests para Detecção e Bloqueio de XSS. Mais detalhes em https://github.com/projeto-siga/siga/pull/2163

- Padronização da mensagem que o usuario recebe ao tentar se logar com alguma informação errada para "usuário ou senha incorreto".

# Versão 10.3.0

30/09/22  
- Funcionalidade para a criação de modelos de documentos capturados para arquivos de vídeo/áudio/cartográficos de tamanho e tipo de arquivo livres. Mais detalhes em https://github.com/projeto-siga/siga/pull/2154

- Correção da pesquisa avançada limitada por datas quando era chamada diretamente do menu pesquisa. Mais detalhes em https://github.com/projeto-siga/siga/pull/2152

# Versão 10.2.6

02/09/22
- Funcionalidade para disponibilizar endpoint para verificar assinatura
Verifica se a assinatura é válida ou não

- Cálculo de Diárias para a JF
Precisamos de relatórios a respeito das diárias que foram pagas. Tem um sistema tipo power bi que é d-1, q faz isso. Surgiu a necessidade de criar um web-service para exportar os dados de modelos, na forma de csv, com parâmetros que fazem parte da entrevista. Esse web-service só estará ativo se fornecermos o parâmetro siga.bi.password.

- Tratamento para os caracteres como travessão, euro... nos campos de entrevista
Nos campos de entrevista é permitido preencher com euro, travessão, mas ao processar, colocava um "?"- foi corrigido
 
- Implementa armazenamento em object storages compatíveis com S3
Funcionalidade para fazer upload de arquivos grandes

- Ordenação da pesquisa na exportação para CSV. Melhoria da funcionalidade de exportação para CSV dos resultados da pesquisa da Tela de Pesquisa Avançada. Atualmente os resultados exportados estão com uma ordenação diferente do apresentado em tela. Mais detalhes em https://github.com/projeto-siga/siga/pull/2146

26/08/22
- Configuração para habilitar ou desabilitar a pesquisa genérica via X-JUS
Num primeiro momento o X-JUS será desabilitado na caixa de busca e só irão trabalhar com a pesquisa avançada. Quando a tela estiver unificada, com mais filtros e facets, essa pesquisa será desabilitada e passarão a utilizar apenas a interface visual do X-JUS.

19/08/22
- Pesquisa Avançada com Montador Query Nativo
O plano de acesso da pesquisa avançada com a query HQL se tornou inviável para órgãos que produzem grandes volumes de documentos. Então, com foco em performance e otimização do uso de CPU do banco, foi implementado um MontadorQueryNative para a pesquisa, com o uso de hints, que são fundamentais para que execute com o melhor plano de acesso.

- Registro de logs de acessos a conteúdo de Documento via API
Registrar também acessos a API uma vez que atualmente não há registro de logs de requisições de endpoints da API. Mais detalhes em https://github.com/projeto-siga/siga/pull/2139

12/08/22
- Funcionalidade de registro de log de visualização de Documentos
Foi desenvolvida uma função para registrar logs de visualização de documentos por parte dos usuários, em alguns pontos do sistema, após o documento ter sido exibido.
São armazenadas informações de data, hora e usuário/unidade que visualizou.

05/08/22
- Refatoramento e correção da funcionalidade de Publicação no Portal da Transparência
Uma vez que a funcionalidade de Publicação no Portal da Transparência está desatualizada e incompatível com algumas evoluções do sistema, principalmente na lógica dos Marcadores, o que ocasionava erro no momento da seleção dos mesmos antes do envio para a publicação, foram feitos o refatoramento e a correção da funcionalidade.
FIX: Erro ao publicar com marcação do móbil geral

15/07/22
- Inclusão da propriedade limite dias na pesquisa 
Foi incluída a propriedade de limite de dias na pesquisa

- Melhorias na funcionalidade de envio do Documento para visualização externa
A funcionalidade de envio de código para acesso externo ao documento estava apresentando erro ao acessar o endereço sigaex/public/app/autenticar sem o parâmetro de número de referência do documento. Além disso não dispunha do recurso de revogação desse acesso caso fosse necessário pelo operador do sistema.
Então um botão “Revogar Visualização Externa” foi adicionado ao Histórico para possibilitar a revogação do acesso ao Documento e foi adicionado o número de referência do Documento no corpo do email.

- API - GET /pessoas Pesquisa de pessoas
Criação de nova permissão "Acesso a dados pessoais sensíveis" que caso habilitada irá exibir o e-mail no WS de pessoa.

- Correção serviço anexar arquivo ao documento 
Serviço de anexar arquivo (DocumentosSiglaAnexarPost) não estava permitindo anexar PDF a um documento.

08/07/22
- Substituição do JWT pelo CpToken no envio do Documento para visualizacao externa 
Foi feita a substituição do JWT pelo CpToken no envio do código de acesso para visualização externa do documento, que visa garantir a persistência, rastreabilidade através da movimentação e possibilidade de revogação do código.

- Link permanente - download assíncrono
Pemite a concatenação de documentos na tela de link permanente (mesma concatenação já existente no documento completo)

- Melhorias da funcionalidade para enviar um Documento para visualização externa
Foi habilitada a funcionalidade "Enviar Para Visualização Externa" através do “Tipo de Configuração”:“Movimentar” e “Tipo de Movimentação”:"Envio para Visualização Externa".
Houve a melhoria do formato do código de acesso ao documento contido na tela de envio e email.
Houve a remoção do Código de acesso ao Documento.
Houve a adição de mensagem de confidencialidade no corpo do e-mail
 
01/07/22
- Funcionalidade para enviar um Documento para visualização externa
Foi adicionado o botão "Enviar para Visualização Externa".
Token e url passam a ser gerados e enviados no e-mail.
Foi criado o campo “Código de acesso ao documento”.
O token é validado e expira em 30 dias.
O evento de envio é registrado.

- Correção da Constraint Criada no Script V116 onde não foram tratados dados inativos
Quando é alterado o nome, o sistema aplica a alteração para registros ativos e inativos. A data fim é copiada para o novo registro quando ele é um registro inativo. Isso fazia com que a constraint fosse violada no formato anterior, onde a data fim compunha o indíce.
Nessa nova constraint, não foi aplicado o NOVALIDATE. Os dados devem ser analisados e tratados para evitar sujeiras e erros em outras funcionalidades onde há mais de um registro ativo com o mesmo conjunto de chave:
Órgão, Cargo, Função, Unidade e CPF

- Ajuste na mensagem quando usava o Voltar do Browser 
Ao autenticar o documento e clicar no botão voltar, o sistema emitia a mensagem que não era permitido e mandava rever as configurações do modelo. O erro estava na regra que não permite autenticar duas vezes.
Com a correção o sistema passa a exibir a mensagem “Não é permitido autenticar o documento: XXXX-CAP-2022/00001 está autenticado com token ou senha.”

24/06/22
- Configuração de notificação por e-mail 
Habilitar ou desabilitar um órgão através da página "Configurar Permissões" para que seus usuários tenham ou não acesso a configuração implementada
E-mails do módulo documental que serão enviados caso o usuário opte em receber
•	Notificações de marcadores destinados ao meu usuário ou minha unidade:
•	Documento foi tramitado para a minha unidade
•	Documento foi tramitado para o meu usuário
•	Fui incluído como cossignatário de um documento
•	Fui incluído como responsável pela assinatura

- Problema para Redefinir Acesso 
A redefinição de acesso não estava sendo respeitada quando o documento não estava assinado. Foi corrigida a falha.

- Funcionalidade para possibilitar restringir a visualização externa de documentos
Atualmente o sistema possibilita o acesso de um usuário externo (sem autenticação) a um documento através do link de consulta de autenticidade contido no rodapé do mesmo.
Foi implementava uma nova funcionalidade referente ao protocolo de acompanhamento de
documentos, cujo o objetivo é garantir que o usuário externo do sistema não visualize os
conteúdos em sua totalidade.

06/05/22

- Acrescentando vínculos de alteração, revogação e cancelamento para evitar que os usuários usem estes documentos indevidamente. mais detalhes em https://github.com/projeto-siga/siga/pull/2103
