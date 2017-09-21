Módulo Sigadoc Signer - Informações Técnicas - Assinador Externo
1. Objetivo

   Esta funcionalidade foi incorporada ao SIGA-DOC para listar documentos, obter o hash, salvar assinaturas e visualizar PDFs do próprio SIGA-DOC.

 

2. Recursos Necessários

   Não é necessário disponibilizar recursos, pois está embutido no SIGA-DOC


3. Expectativa de Escala de Usuários 

   Esta aplicação não é acessada diretamente pelos usuários.
   A expectativa é que todos os usuários do assijus acionem indiretamente esta funcionalidade

 

4. Perfil de Usuários

   Não se aplica


5. Disponibilidade de acesso  

   Este sistema deve estar disponível apenas internamente nos endereços http://siga.jfrj.jus.br/sigaex/public/app/assinador-externo/doc

 

6. Restrições de Segurança

   Não há restrições de segurança conhecidas.

 

7. Restrições de Ambiente

   Não há restrições de ambiente conhecidas.

 

8. Requisitos de Segurança

   Não há requisitos de segurança conhecidos.

 

9. Dependências e Conexões

   9.1 Armazenamento 
      Esta aplicação não persiste dados no banco de dados ou em disco

 

   9.2 Acesso a serviços internos

      9.2.1 no Servidor 

         Esta aplicação acessa o banco de dados do siga-doc
         Esta aplicação usa a API do blucservice (/validate)

 

      9.2.2 no Cliente

         Não se aplica


   9.3 Acesso a serviços externos

      9.3.1 no Servidor  

         Não se aplica


      9.3.2 no Cliente

         Não se aplica

   9.4 API

      Esta aplicação provê serviços REST para outras aplicações através do endereços
      http://siga.jfrj.jus.br/sigaex/public/app/assinador-externo/doc/list
      http://siga.jfrj.jus.br/sigaex/public/app/assinador-externo/doc/{id}/hash
      http://siga.jfrj.jus.br/sigaex/public/app/assinador-externo/doc/{id}/sign

10. Cliente

   Não se aplica

11. Detalhes de implantação

   11.1 no Servidor

      A implantação deste sistema é realizada através do arquivo sigaex.war que deve ser instalado no servidor de aplicação.

      Propriedades no servidor de aplicação com valores de exemplo (standalone.xml)

            sigadocsigner.url=http://localhost:8080/sigaex/public/app/assinador-externo
            sigadocsigner.password=xxxxxxxxx
            siga.ex.assinador.externo.password=xxxxxxxxxxxx

      Porta
           Executado por padrão na porta 8080


   11.2 no Cliente

          Não se aplica


12. Referências adicionais 

      - Diagrama de sequência com interação entre os componentes
      - O código fonte está armazenado no github, mais especificamente na classe ExAssinadorExternoController.java
      os webservices “signers” estão protegidos por senhas que devem ser informadas para acessá-los. A senha é definida na 
      propriedade sigadocsigner.password=xxxxxxx
      - Estas considerações estão descritas no conhecimento TRF2-GC-2016/00156 (http://siga.jfrj.jus.br/sigagc/app/exibir/TRF2GC201600156)