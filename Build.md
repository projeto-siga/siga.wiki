# Explica o processo de build dos componentes do siga.

<h3><FONT color="red">ATENÇÃO: Este documento ainda não está completo. Portanto, desconsidere o seu conteúdo!</FONT></h3>


# Introdução

O SIGA é composto de diversos projetos. Cada projeto tem uma estrutura padrão de diretórios e arquivos que são necessários para sua correta compilação e execução. Este documento tem por objetivo explicar como combinar todos os arquivos de forma correta e empacotá-los em arquivos que podem ser disponibilizados em um ambiente de execução.


# Detalhes

Para que todos os projetos estejam organizados de forma consistente e para que possamos obter os arquivos binários corretos para cada versão do código fonte, o SIGA utiliza o apache maven.



## Ferramentas necessárias

maven

## Arquivos importantes

## Organização dos arquivos

## Dependências

## Configurando o repositório do Ivy

## Configurando o Ambiente de desenvolvimento

## Gerando uma versão a partir do código fonte

## Problemas conhecidos

### Projetos play não iniciam com maven

** Erro
    Failed to execute goal com.google.code.maven-play-plugin:play-maven-plugin:1.0.0-beta6:run (default-cli) on project sigasr: ?: Java returned: -1 -> [Help 1]
** Causa

O processo do maven iniciado anteriormente não foi terminado pelo eclipse

* Solução

Mate o processo java.exe


Alternativa para que o erro não ocorra com frequência:

1) Inicie o play via linha de comando. Dessa forma, quando o maven é encerrado, o java.exe é encerrado também.