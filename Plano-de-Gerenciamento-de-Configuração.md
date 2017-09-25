### Histórico de Revisão
        
|Data|Versão|Descrição|Autor(es)|           
|-----|------|---------|----------|            
|20/09/17|1.0|Criação do Documento|Marcelo Martins|  
|22/09/17|2.0|Inserção das seções 1,2,3 e 4| Marcelo Martins|
|25/09/17|3.0|Inserção das seções 5,6 e 7| Marcelo Martins|

## 1 - Introdução

Neste documento, será descrito o planejamento dos principais itens relevantes em relação a Gerência de Configuração do Projeto. Objetiva-se por meio deste, definir as Políticas de Configuração do projeto, que serão utilizadas ao longo do desenvolvimento e manutenção do mesmo.

## 2 - Item de configuração

Um item de configuração é um artefato produzido no projeto que necessite de gerenciamento (itSMF, 2002). Portanto, para determinar quais ferramentas serão utilizadas e métodos de versionamento, determina-se quais serão os artefatos que se tornarão itens de configuração. Para o contexto deste projeto, serão considerados dois principais itens de configuração a serem mantidos:

Documentos: Arquivos em texto contendo planejamentos, descrição do produto e projeto e outros semelhantes.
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

### 4.2 - Política de Branches

A branch master será sempre atualizada a partir da branch devel. As branchs de desenvolvimento das funcionalidades deverão ser criadas sempre a partir da branch devel. Uma vez que as funcionalidades estejam concluídas deve ser aberto o Pull Request para a branch devel.

A integração contínua será configurada nas branches devel e master, e os Pull Requests só serão integrados à elas uma vez que as builds estejam passando.

Nos pontos de entrega, será aberto um "Pull Request" da branch devel para a branch master do repositório oficial. Desta forma visa-se garantir a estabilidade da branch master do repositório oficial.

### 4.3 - Utilização das Branches

Sempre que uma equipe de desenvolvimento for começar a trabalhar em algum Caso de Uso ou História de Usuário, deve-se criar a branch a partir da devel, com o padrão definido abaixo:

### Padrão para Casos de Uso:

Nome da branch iniciada com UCX, onde X é o número de identificação do Caso de Uso. Em seguida o nome do Caso de Uso, com palavras em minúsculo e separadas por underline.
Ex: UC02_manter_checklist

### Padrão para Histórias de Usuário:

Nome da branch iniciada com USX, onde X é o número de identificação da História de Usuário. Em seguida o nome da História de Usuário, com palavras em minúsculo e separadas por underline. Para Histórias Técnicas deve-se aplicar o mesmo padrão, porém substituindo USX por TSX, sendo X o número de identificação da História Técnica.

Ex: US02_manter_checklist

Ex: TS3_refatorar_classe_manter_cheklist

### 4.4 - Política de aprovação

Para que o "Pull Request" das funcionalidades seja devidamente aceito, esta deve estar devidamente testada e conforme os padrões de commit e estilo de código. Além disso, a build da Integração Contínua deve estar "passando" para tal funcionalidade.

### 4.5 - Uso das Issues

Durante a segunda release, deverão ser utilizadas issues para mapear as demandas das Histórias de Usuário, de modo que cada issue deve ser identificada com labels que facilitem o seu mapeamento com as Histórias. Haverão labels para cada história desenvolvida, e além destas haverão as seguintes label padrão:

Bug;
Documentation;
Software configuration Management;

## 5 - Gerenciamento repositórios de documentação

A documentação do projeto ficará armazenada na wiki do proprío repositorio.

### 5.1 - Política de Commits

Os commits realizados no repositório do projeto deverão seguir o padrão definido abaixo:

Mensagem do commit em inglês, com verbo no infinitivo indicando o propósito do commit.
Ao commitar utilizar-se da linha de comando $git commit -s

### 5.2 - Política de Branches

A branch master será sempre utilizada para manter os documentos. Não há restrições quanto a criação novas branches para propósitos de edição, adição ou exclusão de artefatos. Deve-se saber que contribuidores externos sem permissão de escrita no repositório, devem submeter um merge request a partir de um repositório fork.

### 5.3 - Versionamento do documento

O versionamento será mantido através de uma tabela, que segue o padrão baseado nos templates do RSC (2001), com isso conseguiremos descobrir quem foi o autor responsável pelas as alterações nos documentos.

|Data|Versão|Descrição|Autor|
|-----|--------|------|-----|
|DIA/MÊS/ANO que foi realizada a alteração|Versionamento do documento, seguindo o padrão 0.X,1.X, 2.X, ..., N.X no qual muda-se de versão quando há alterações substanciais no artefato desde sua versão N.0|Descreve qual seção foi modificada ou qual alteração foi feita no artefato|Nome do autor/responsável pela alteração|

## 6 - Monitoramento e controle

A equipe de gerenciamento do projeto manterá sobre revisão constante todos os artefatos produzidos para verificar se estão de acordo com o que foi estabelecido neste planejamento. Caso alguma política tenha sido violada, o responsável será notificado e deverá corrigir imediatamente para manter a padronização nos itens conforme este plano.

## 7 - Referências

itSMF. International: IT Service Management, an introduction. London: Van Haren Publishing, 2002. RSC. Rational Software Corporation. Templates em HTML. 2001. Acessado em: 24 de Março de 2017. Disponível em: http://www.funpar.ufpr.br:8080/rup/webtmpl/index.htm.
