O Siga-Doc realiza assinaturas digitais através da integração um software open-source e gratuito chamado Blue Crystal - BluC.

https://github.com/bluecrystalsign

O principal artefato que foi desenvolvido para essa integração é o arquivo assinatura-digital.js, e ele pode ser utilizado para facilitar a integração do BluC com qualquer outra aplicação web.

https://github.com/projeto-siga/siga/blob/vraptor-bluc/sigaex/src/main/webapp/javascript/assinatura-digital.js

Este JavaScript pressupõe a existência de alguns campos no documento HTML. Esses campos, geralmente definidos como _input type="hidden"_, serão localizados através de seus nomes e as informações contidas ali serão utilizadas para obter os dados necessários à assinatura. Abaixo descreveremos cada campo e sua função:

* ad_url_base: url onde se encontra o sistema que fornecerá os dados e armazenará a assinatura. Ex.: http://siga.trf2.jus.br
* ad_url_next: url para onde deve ser feito um redirect depois que a assinatura for concluída: Ex.: /sigaex/app/expediente/doc/exibir?sigla=TRF2-MEM-2015/00001
* ad_descr_0: código do documento a ser assinado. Ex.: TRF2-MEM-2015/00001
* ad_url_pdf_0: url onde pode ser obtido o PDF no caso de assinatura PKCS#7 ou o pacote assinável da ICP-Brasil no caso de assinatura com política. Quando se tratar de assinatura com política, o assinatura-digital.js enviará um parâmetro adicional na _query string_ chamado certificadoB64, contendo o certificado que será utilizado na assinatura em codificação Base64. Ex.: /sigaex/app/arquivo/exibir?arquivo=TRF2MEM201500001.pdf
* ad_url_post_0: url que receberá um POST com os dados da assinatura para serem gravados no banco de dados. Ex.: /sigaex/app/expediente/mov/assinar_gravar
* ad_url_post_password_0: url que recebe os dados de uma assinatura apenas com login e senha. Essa não é uma funcionalidade específica da integração com o BluC, mas pode ser usada para permitir que o sistema faça assinaturas digitais mais simples, que não necessitam de token ou smartcard. Ex.: /sigaex/app/expediente/mov/assinar_senha_gravar

				
				<tags:assinatura_botoes
					autenticar="${autenticando}"
					assinarComSenha="${f:podeAssinarComSenha(titular,lotaTitular,doc.mobilGeral)}"/>