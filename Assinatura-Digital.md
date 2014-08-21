# Página que reúne informações sobre assinatura digital no siga.

# Introdução

O SIGA-DOC permite fazer assinatura digitais em documentos. Este documento tem a finalidade agregar informações sobre o uso da assinatura digital no sistema.

# Detalhes

Descrição básica do processo de assinatura digital no siga-doc:

1. A página com o documento a ser assinado é carregada com um atributo (conteudo_b64) que contém um blob do PDF convertido em base64.
1. Os bytes desse base64 é enviado para a capicom (ou applet) e é solicitada a senha ao usuário.
1. A capicom (ou applet) retorna os bytes da assinatura que é enviada ao servidor (ExMovimentacaoAction.aAssinarGravar() ou ExMovimentacaoAction.aAssinarMovGravar()) via atributo assinaturaB64
1. No servidor, a assinatura é completada com políticas, se necessário. (CdService.validarECompletarAssinatura())
1. No servidor, a assintura é validada (a assinatura é confrontada com os bytes do documento.)