# Explica o procedimento de deploy no âmbito da JFRJ.

<h1><font color="red" size="5">ESTE DOCUMENTO SÓ É VÁLIDO PARA A JFRJ E AINDA ESTÁ EM DESENVOLVIMENTO</font></h1>
# Introdução

Este documento reúne os passos necessários para realizar o deploy no âmbito da JFRJ. 


# Procedimentos

## Exporte os projetos

- Exporte os projetos no eclipse para o diretório c:\deploy

## Faça backup

- Para cada ambiente (desenv, homolo, treina e prod) faça os passos abaixo

- Crie o diretório {{{c:\deploy\por data\[- Copie os projetos, siga.propeties e freemarker.xml para {{{c:\deploy\por data\[ambiente](ambiente]\[ano.mes.dia]\bkp}}})\[## Faça o deploy

- Copie os projetos exportados do diretório {{{c:\deploy}}} para {{{c:\deploy\por data\[ambiente](ano.mes.dia]\bkp}}})\[- Pare um nó do cluster por vez
- Faça o deploy dos projetos
- Levante o nó do cluster
- Teste diretamente a versão do nó do cluster
- Repita o deploy para cada nó do cluster

## Marque a versão

- Defina o número da versão
- Renomeie o diretório {{{[ano.mes.dia](ano.mes.dia]}}})}}} dos ambientes para {{{v[- Crie uma tag com o {{{[num_versao](num_versao][ano.mes.dia]}}})}}} no repositório
- Faça o push da tag

## Atualize a documentação da versão

- Vá até o wiki
- Edite o documento Versões do siga e insira a nova versão
- Coloque as informações principais da versão
- Faça o upload do siga.properties.template se o siga.properties foi alterado
 