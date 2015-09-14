# Informações para a implantação no Oracle Database.

# Introdução

Informações básicas sobre a implantação no Oracle Database.


# Questões

- **Qual os SCHEMAS de BD utilizados?**

     Os SCHEMAS são: 

1. CORPORATIVO - referente às tabelas relacionadas à pessoas, lotações, identidade e afins.
1. SIGA - referente às tabelas relacionadas à documentos e afins.
1. SIGAWF - referente às tabelas relacionadas à WORKFLOW.


- **Qual o volume inicial, taxa de crescimento anual e número de usuários?**

- Volume de um banco inicial com as tabelas de código:

```       
||**SCHEMA**||**Ocupação(MB)**|| 
||CORPORATIVO||            9,4 ||
||SIGA||            9,6 ||
||SIGAWF||            7,9 ||
```

- Crescimento:
         
         Crescimento com base na data de registro dos documentos para o cálculo de ocupação:

         (TMOD) - Tamanho médio de ocupação por documento, levando-se em conta os documentos e tabelas auxiliares.
         (TSEG) - Ocupação atual dos segmentos das TABLESPACES para os SCHEMAS do SIGA-DOC.
         (NDOC) - número de documentos.

          TMOD = TSEG / NDOC = 83.867.759 KB / 519.893 ~= 158KB.

Tabela de ocupação anual estimada do SIGA-DOC 

```
||**ANO**||**Documentos**||**Ocupção no ano(KB)**||**Acumulado(KB)**||**Cescimento %**|| 
||2006||3.794||599.452||0||0||      
||2007||46.086||7.281.588||599.452||1.215%||  
||2008||71.009||11.219.422||7.881.040||142%|| 
||2009||116.817||18.457.086||19.100.462||97%|| 
||2010||135.287||21.375.346||37.557.548||57%|| 
||2011||147.652||23.331.860||58.932.894 ||40%||
```


- Número de usuários:

         Dos 6.182 usuários cadastrados, 4.582 já utilizaram o sistema.


- **Como é enviado o banco de dados?**

     Os  SCHEMAS são enviados tanto por SCRIPT quanto por .DMP, gerado pelo utilitário EXP da ORACLE .
 
     Observação: A documentação fica em arquivos do tipo “leiame.txt”, dentro dos  diretórios.


- **Como é armazenado o banco de dados?**

    Em campos do tipo BLOB.


- **Qual é o tamanho médio dos documentos?**

    A ocupação média dos documentos, levando em consideração anexos, movimentações, etc. É de 158KB. Se levarmos em consideração apenas o documento a ocupação média é 15 KB.

    




         