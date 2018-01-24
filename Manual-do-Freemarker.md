### Manual da Linguagem Freemarker
https://freemarker.apache.org/docs/index.html

### Variáveis internas

Documento: https://github.com/projeto-siga/siga/blob/master/siga-ex/src/main/java/br/gov/jfrj/siga/ex/AbstractExDocumento.java

### Arquivo interno [default.ftl](https://github.com/projeto-siga/siga/blob/master/siga-ex/src/main/resources/br/gov/jfrj/siga/ex/util/default.ftl)

Cria as principais macros que estarão disponíveis para todos os modelos.

* [#macro parte id titulo depende="" responsavel="" bloquear=true esconder=false]

[#-- Assinatura de Parte de Documento Colaborativo --]
[#macro assinaturaParte doc parte formatarOrgao=false]

[#function par parameter]

[#function formatarCPF fmtCPF_param]

[#function validarCPF vldCPF_cpfrecebido] 

[#function fmtvldCPF fmtvldCPF_param]

[#macro dumpall]

[#macro dump]

[#macro br]

[#macro atualizaoculto var valor="" default="1"]

[#macro msgid idspan texto vermelho=false]

[#macro memooculto var titulo colunas linhas reler=false obrigatorio=false default=""]

[#macro dumpvarantes]
[#-- Início do comentário
Aplicação: Realiza um dump antes da execução do template

[#macro dumpvardepois]
[#-- Início do comentário
Aplicação: Realiza um dump depois da execução do template

[#macro entrevista acaoGravar="" acaoExcluir="" acaoCancelar="" acaoFinalizar=""]

[#macro documento formato="A4" orientacao="retrato" margemEsquerda="3cm" margemDireita="2cm" margemSuperior="1cm" margemInferior="2cm"]

[#macro gravacao]

[#macro finalizacao]

[#macro assinatura]

[#macro pre_assinatura]

[#macro resumo visivel=false]

[#macro topico descricao valor]

[#macro grupo titulo="" largura=0 depende="" esconder=false]

[#macro div id="" depende="" suprimirIndependente=false]

[#macro texto var titulo="" largura="" maxcaracteres="" idAjax="" reler="" relertab="" obrigatorio="nao" default=""]

[#macro oculto var valor="" default=""]

[#macro checkbox var titulo="" default="Nao" idAjax="" reler=false onclique="" obrigatorio=false id=""]

[#macro radio titulo var reler=false idAjax="" default="Não" valor="Sim" onclique=""]

[#macro editor_antigo var titulo="" default=""]

[#macro editor var titulo="" default=""]

[#macro selecao var titulo opcoes reler=false idAjax="" onclick="" pontuacao=":"]

[#macro memo var titulo colunas linhas reler=false obrigatorio=false default=""]