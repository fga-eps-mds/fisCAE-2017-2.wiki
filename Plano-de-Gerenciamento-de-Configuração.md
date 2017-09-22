### Histórico de Revisão
        
|Data|Versão|Descrição|Autor(es)|           
|-----|------|---------|----------|            
|20/09/17|1.0|Criação do Documento|Marcelo Martins|  
|22/09/17|2.0|Inserção das seções 1,2,3 e 4| Marcelo Martins|

## 1 - Introdução

Neste documento, será descrito o planejamento dos principais itens relevantes em relação a Gerência de Configuração do Projeto. Objetiva-se por meio deste, definir as Políticas de Configuração do projeto, que serão utilizadas ao longo do desenvolvimento e manutenção do mesmo.

## 2 - Item de configuração

Um item de configuração é um artefato produzido no projeto que necessite de gerenciamento (itSMF, 2002). Portanto, para determinar quais ferramentas serão utilizadas e métodos de versionamento, determina-se quais serão os artefatos que se tornarão itens de configuração. Para o contexto deste projeto, serão considerados dois principais itens de configuração a serem mantidos:

Documentos: Arquivos em texto contendo planejamentos, relatórios de reunião, descrição do produto e projeto e outros semelhantes.
Código: É um dos artefatos resultantes da execução deste projeto, sendo composto por conjunto de arquivos texto, que conterão código de uma ou mais linguagens de programação, HTML ou CSS.

## 3 - Ferramentas

### 3.1 - Docker

Para configuração automatizada do ambiente de desenvolvimento foi utilizado o Docker. Ele possibilita o empacotamento da aplicação inteira dentro de um container, se tornando assim, portável e acessível a qualquer outro Host que possua o Docker instalado.

Para que o Docker funcione, é necessário instala-lo, através do seguinte [Link](https://docs.docker.com/engine/installation/). Após isso é necessário que instale o [docker-compose](https://docs.docker.com/compose/install/).

### 3.2 - Travis CI

A ferramenta web Travis CI será utilizada no projeto para integração contínua nos repositórios do GitHub, e será configurada nas branch devel e master do repositório de desenvolvimento.

### 3.3 - Git / GitHub

O Git será a ferramenta utilizada para controle de versões e gerenciamento do código produzido e da própria documentação inerente ao código, a qual será armazenada na estrutura de uma Wiki. Para hospedagem do código fonte, documentações e outros itens do projeto será utilizado um repositório no Github.

## 4 - Gerenciamento de repositórios de código

Será mantido apenas um repositório principal no Github, junto a organização da Faculdade Gama no Github para projetos desenvolvidos pelas disciplinas de Gestão de Portfólio e Projetos de Software e Métodos de Desenvolvimento de Software, onde se encontrara os dados para configuração do ambiente.

### 4.1 - Política de Commits

Os commits realizados no repositório do projeto deverão seguir o padrão definido abaixo:

Mensagem do commit em inglês, com verbo no infinitivo indicando o propósito do commit.
Ao commitar utilizar-se da linha de comando $git commit -s
