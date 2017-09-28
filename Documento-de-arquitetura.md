| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 30/08/2017 | 1.0 | Criação do documento, template do documento de arquitetura, itens 1 e 2.  | Mônica Galvão e Amanda Bezerra|
| 30/08/2017 | 2.1 | Adição de conteúdo aos tópicos 3 e 9 | Amanda Bezerra |
| 31/08/2017 | 2.2 | Adição inicial de conteúdo e estruturação do documento | Eduardo Júnio |
| 01/09/2017 | 3.0 | Elaboração do Diagrama de Caso de Uso | Amanda Bezerra, José Aquiles, Mateus Augusto, Eduardo Júnio, Luís Bruno e Marcelo Oliveira |
| 03/09/2017 | 4.0 | Revisão dos tópicos 3, 7 e 9 e estruturação do documento| Amanda Bezerra |
| 04/09/2017 | 4.1 | Adição de imagens do drive e conteúdo nos tópicos 8.1.2 e 5.2 | José Aquiles |
| 04/09/2017 | 4.2 | Visão geral dos casos de uso, tópico 4.0 e sub-tópicos | Mateus Augusto |  
| 04/09/2017 | 4.3 | Adição de conteúdo ao tópico 6 | Eduardo Júnio |
| 05/09/2017 | 5.0| Revisão dos itens 1 e 2,  adição do item 10 e 11. | Mônica, Miguel, Luis |
| 08/09/2017 | 6.0 | Revisão dos tópicos 2, 3, 5 e 8 conforme sugestões de GPP | Mônica Galvão |
| 19/09/2017 | 6.1 | Atualização do Diagrama de Caso de Uso | Amanda Bezerra, Luis Bruno, Eduardo Júnio, Mônica Galvão, Mateus Sousa, Miguel Siqueira, José Aquiles |
| 26/09/2017 | 6.2 | Atualização do Diagrama de Caso de Uso e Descrição de Caso de Uso | Amanda Bezerra, Luis Bruno, Eduardo Júnio, Mônica Galvão, Mateus Sousa, José Aquiles, Marcelo Oliveira, Matheus Costa, Ramon Sales e Hugo Catarino |

## Sumário

1. [Introdução](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#1-introdu%C3%A7%C3%A3o)       
  1.1 [Finalidade](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#11-finalidade)            
  1.2 [Escopo](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#12-escopo)    
  1.3 [Definições, Acrônimos e Abreviações](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#13-defini%C3%A7%C3%B5es-acr%C3%B4nimos-e-abrevia%C3%A7%C3%B5es)                              
  1.4 [Visão Geral](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#14-vis%C3%A3o-geral)

2. [Representação da Arquitetura](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#2-representa%C3%A7%C3%A3o-da-arquitetura)

3. [Metas e Restrições de Arquitetura](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#3-metas-e-restri%C3%A7%C3%B5es-da-arquitetura)        
  3.1 [Ambiente e Ferramentas de Desenvolvimento](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#31-ambiente-e-ferramentas-de-desenvolvimento)         
  3.2 [Segurança](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#32-seguran%C3%A7a)         
  3.3 [Integração de Software Pronto](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#33-integra%C3%A7%C3%A3o-de-software-pronto)

4. [Visão de Casos de Uso](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#4-vis%C3%A3o-de-casos-de-uso)          
  4.1 [Atores](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#41-atores)                
  4.2 [Diagrama de Caso de Uso](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#42-diagrama-de-caso-de-uso)              
  4.3 [Descrição de Caso de Uso](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#43-descri%C3%A7%C3%A3o-de-caso-de-uso)

5. [Visão Lógica](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#5-vis%C3%A3o-l%C3%B3gica)              
  5.1 [Visão Geral](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#51-vis%C3%A3o-geral)                 
  5.2 [Pacotes de Design Significativos do Ponto de Vista da Arquitetura](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#52-pacotes-de-design-significativos-do-ponto-de-vista-da-arquitetura)

6. [Visão de Processos](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#6-vis%C3%A3o-de-processos)

7. [Visão de Implantação](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#7-vis%C3%A3o-de-implanta%C3%A7%C3%A3o)

8. [Visão de Implementação](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#8-vis%C3%A3o-da-implementa%C3%A7%C3%A3o)         
  8.1 [Visão Geral](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#81-vis%C3%A3o-geral)           
  8.2 [Camadas](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#82-camadas)              
  &nbsp;&nbsp;&nbsp;&nbsp;8.2.1 [Model](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#821-model)           
  &nbsp;&nbsp;&nbsp;&nbsp;8.2.2 [View](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#822-view)             
  &nbsp;&nbsp;&nbsp;&nbsp;8.2.3 [Template](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#823-template)             

9. [Tamanho e Desempenho](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#10-tamanho-e-desempenho)                            

10. [Qualidade](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#11-qualidade)                    

11. [Referências](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura#12-refer%C3%AAncias)                   


# 1. Introdução
## 1.1 Finalidade.  
<p align ="justify">Este documento tem por objetivo selecionar e demonstrar as decisões arquiteturais significativas que foram tomadas em relação ao implementação do projeto “FisCAE”, desenvolvido pelos alunos da  disciplina de Métodos de Desenvolvimento de Software, gerido pelos alunos da disciplina Gestão de Portfólios e Projetos de Software, e que possui como cliente representando o Tribunal de Contas da União a senhora Marcela de Oliveira Timoteo.</p>

## 1.2 Escopo     
<p align="justify">Este artefato documenta a arquitetura a ser implementada no software e abrange assuntos relacionados à metas e restrições arquiteturais, visões de casos de uso, processos, implementação, dados e lógica além de questões de desempenho, tamanho e qualidade relacionados ao projeto FisCAE.</p>

# 1.3 Definições, Acrônimos e Abreviações.     
<p align="justify">Alguns dos acrônimos, definições e abreviações usados neste documento são:</p>	  	
<li>PNAE - Programa nacional de alimentação escolar.</li>	    
<li>CAEs – Conselhos de alimentação escolar.</li>      
<li>TCU – Tribunal de contas da união.</li>
<li>MDS - Disciplina Métodos de Desenvolvimento de Software.</li>   	
<li>GPP - Disciplina Gestão de Portfólios e Projetos de Software.</li>
<li>MVC - Arquitetura padrão Model View Controller.</li>
<li>MTC - Arquitetura padrão do Django, Model, template, view.</li>
<li>HTML - HyperText Markup Language, linguagem padrão para construção de páginas web.</li>
<li>XML - Extensible Markup Language, linguagem de marcação usada para diversas finalidades de estruturação de ambientes visuais ou interfaces.</li>


## 1.4 Visão Geral
<p align="justify">Este documento faz a descrição e o detalhamento das características arquiteturais identificando possíveis problema relacionados à arquitetura do software “FisCAE” a ser desenvolvido. Inicialmente apresentamos a arquitetura da solução proposta por nós, em seguida são descritas as metas e restrições desta arquitetura. Ao longo do documento será especificado os diagramas de casos de uso, os pacotes e classes, além da representação da modelagem de dados. Serão apresentadas também os recursos que definem tamanho, desempenho e qualidade do software, além das nuances da arquitetura do software propriamente dito.</p>

# 2. Representação da Arquitetura
<p align="justify">Nosso projeto utilizará a arquitetura MTV (model, template, view), que trata-se de um padrão de arquitetura de software baseada na MVC mas adaptada pela framework Django. Ela separa a aplicação em 3 camadas tal como a tradicional MVC. A camada Model que manipula dos dados, a Template, onde há a interação com o usuário e a View, onde ficam as ações e trata as requisições do usuário

</p>
<img src="https://image.slidesharecdn.com/fundamentosdj-150316184655-conversion-gate01/95/fundamentos-de-django-mini-curso-gratuito-6-638.jpg?cb=1426533050" alt="MTV">
<p>Figura 1</p>
<p>Fonte: https://pt.slideshare.net/CursosDevcode/fundamentos-dj-45913014</p>


# 3. Metas e Restrições da Arquitetura
## 3.1 Ambiente e Ferramentas de Desenvolvimento
<p align="justify">O sistema será desenvolvido para funcionar em todos os navegadores web e terá comportamento responsivo, portanto adaptando-se adequadamente a navegadores desktop e mobile.
Utilizaremos o modelo MTV como padrão arquitetural de nosso sistema e
todos os recursos do sistema deverão estar disponíveis em Português(Brasil). 
A aplicação será acessada por conexão de internet de qualquer computador ou Smartphone com acesso a mesma.
As ferramentas de desenvolvimento serão:</p>

+ Linguagem Python em sua última versão oficial 3.6.2;
+ Framework Django em sua última versão oficial 1.11.4.

## 3.2 Segurança
<p align="justify">O sistema lidará com informações sensíveis que devem ter acesso restrito à Conselheiros e Fiscais do TCU, assim, os seguintes aspectos da segurança deverão ser cobertos:</p>

+ Autenticação: para ter acesso aos recursos do sistema o usuário deverá logar-se utilizando senha e um identificador como e-mail ou nome de usuário cadastrado e devidamente aprovado;
+ Autorização: os níveis de acesso aos recursos irão variar de acordo com o perfil do usuário (Conselheiro ou Fiscal).

## 3.3 Integração de Software Pronto
<p align="justify"> Os dados e informações coletados pelos Conselheiros e inseridos no sistema alimentarão a base de dados da Nuvem Cívica do TCU, também chamada de AppCivico. O sistema também utilizará a Nuvem Cívica para acessar dados importantes para o desenvolvimento das atividades dos Conselheiros, como por exemplo, informações georreferênciadas sobre escolas públicas.</p>
<p align="justify">A Nuvem Cívica é uma plataforma que fornece acesso à dados abertos do governo afim de auxiliar o desenvolvimento de aplicações voltadas para o TCU.</p>

# 4. Visão de Casos de Uso
## 4.1 Atores
| **Atores** | **Descrição** |
| --- | --- |
| Membros do Conselho | São importantes agentes no controle do PNAE, sendo muitas vezes a principal fonte de informação em relação à ineficiência e/ou irregularidades na utilização dos recursos destinados à alimentação escolar. |
| Membro TCU | É um órgão auxiliar do Congresso Nacional que tem a responsabilidade de exercer a fiscalização da aplicação de recursos públicos federais garantindo a sua correta utilização. |

## 4.2 Diagrama de Caso de Uso
### 4.2.1 Versão 1.0 
![Versão 1.0](https://i.imgur.com/bH3lBXk.jpg)

### 4.2.2 Versão 2.0 
![Versão 2.0](https://i.imgur.com/P6T8AtV.jpg)

## 4.3 Descrição de Caso de Uso
| **Caso de Uso** | **Descrição** |
| --- | --- |
| Manter Documentação | Os Membros do Conselho podem criar, acessar, remover ou alterar os documentos necessários para organização e funcionamento do CAE, como, a Cartilha informativa, Regime Interno, Plano de Ação etc. |
| Agendar Evento | Os Membros do Conselho podem agendar um evento, ou seja, uma visita à uma escola, ou uma reunião entre conselheiros e membros do TCU. |
| Manter Checklist | Os Membros do Conselho podem criar, remover ou alterar algum ponto a ser avaliado no checklist. |
| Manter Relatório | Os Membros do Conselho podem criar, remover ou alterar algum ponto a ser relatado no relatório. |
| Gerar Parecer Conclusivo | Os Membros do Conselho podem elaborar um relatório final, contendo os dados mais relevantes dentre os relatórios gerados. |
| Realizar Denúncia | Os Membros do Conselho podem relatar ao TCU ou à outra autoridade competente sobre alguma irregularidade. |
| Receber Denúncia | O TCU pode receber as denúncias relatadas pelos Membros do Conselho. |
| Receber Relatórios | O TCU pode receber os relatórios feitos pelos Membros do Conselho. |
| Solicitar Relatórios | O TCU pode solicitar relatórios e/ou o parecer conclusivo aos Membros do Conselho. |
| Manter Usuário | Tanto os Membros do Conselho quanto os Membros do TCU podem criar, acessar, alterar e excluir suas contas de usuários no sistema. |

# 5. Visão Lógica
## 5.1 Visão Geral
<p align="justify"> Design Responsivo é uma técnica de estruturação HTML e CSS, em que o site se adapta ao browser do usuário sem precisar definir diversas folhas de estilos para cada resolução.
Na arquitetura MTV, os dados serão lidos, escritos e validados na camada Model. Tudo que diz respeito aos dados serão tratados aqui. Por exemplo a validação dos dados de login do usuário será feita na Model. A camada Template, é a camada responsável por “comunicar-se com o usuário”. É onde as funcionalidades são mostradas na tela, usualmente é feita em XML ou HTML. E o por fim, a View que é responsável por receber todas as requisições do usuário. Seus métodos chamados actions são responsáveis por uma página, controlando qual model usar e qual template será mostrado ao usuário.</p>

<img src="http://i.imgur.com/m4J6jXh.jpg" alt="Django framework">
<p>Figura 2 </p>
<p>Fonte: https://pt.slideshare.net/AnushaChickermane/saasy-maps </p>

## 5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura
![diagrama de classes](https://i.imgur.com/2zi2OZi.png)

# 6. Visão de Processos
<p align="justify">O software será implementado de forma que o mesmo possa ser utilizado simultaneamente, utilizando para isso o paralelismo (threads), em que a cada nova solicitação de conexão à base de dados, um novo processo (“processo filho”) é criado, fazendo com que o tempo de cpu do hardware sobre o qual roda o software seja compartilhado com todos os novos processos.
Ao fim de cada processo “filho”, o mesmo é finalizado, devolvendo à cpu a porção de tempo (tempo de cpu) utilizada, que fica disponível para ser utilizado por um novo processo.
</p>

# 7. Visão de Implantação
<p align="justify">O software será implementado de forma que seja possível utilizá-lo em qualquer navegador web. Será hospedado em um servidor que será escolhido e configurado de acordo com as necessidades do projeto, atentando-se à necessidade de integração com a base de dados do TCU, Nuvem Cívica.</p>

# 8. Visão da Implementação.         

## 8.1 Visão Geral.       
<p align="justify">Será desenvolvido um sistema baseado em camadas MTV (model, template e view), modelo esse utilizado pelo framework Django. A separação em camadas permite tornar independente, uma das outras,  a lógica utilizada em cada camada, permitindo assim a modificação dessas camadas sem alterar o funcionamento das outras. Além disso,como pode se observar na imagem abaixo (figura 2), o sistema baseado em camadas permite uma melhor visualização da forma como as informações são tratadas no sistema, sendo cada camada responsável por uma determinada tarefa dentro do software.</p>

## 8.2 Camadas

### 8.2.1 Model

<p align="justify">É nessa camada que se implementa as classes que serão responsáveis por definir as informações que estarão presentes na tabela de dados (banco de dados) e como esses dados serão acessados , validados , relacionados e etc. Isto é, a model é responsável por conter todas as informações referentes à manipulação de dados.</p>

### 8.2.2 View

<p align="justify">A responsabilidade da camada de view é encapsular a lógica responsável para processar o pedido do usuário e retornar uma resposta. Esta resposta pode ser uma página web, uma imagem, uma página de erro, o que o desenvolvedor da view especificar.</p>

### 8.2.3 Template

<p align="justify">Template é a camada mais externa e visual do software, é basicamente a interface aparente ao usuário, é nessa camada que se define como os dados das camadas inferiores serão apresentados.</p>

# 9. Tamanho e Desempenho
<p align="justify">O sistema será desenvolvido para suportar cerca de 80 mil usuários ativos, que corresponde à quantidade de Conselheiros da Alimentação Escolar que existem atualmente no Brasil.</p>
<p align="justify">O tempo de resposta do sistema pode ser afetado pela qualidade da internet do usuário, mas como visa atender uma grande quantidade de usuários ativos e tratar um grande volume de dados, o sistema será desenvolvido de modo a identificar e elimar gargalos de desempenho.</p>

# 10. Qualidade

<p align="justify">O Django e sua arquitetura MTV propõe um desenvolvimento rápido, elegante e com menos uso de códigos, o que é uma grande vantagem em nosso projeto. Sua premissa, don’t repeat yourself (não se repita), possui um reaproveitamento de código onde suas classes e funções podem ser reutilizadas dentro de seu escopo. Outra grande qualidade do django é sua parte administrativa (Admin), em que fornece uma interface completa automaticamente, a partir dos models no banco de dados, que controlam e gerenciam o conteúdo.</p>

# 11. Referências

+ FUNPAR.UFPR.com. Artefato: Documento de Arquitetura de Software. Disponível em: http://www.funpar.ufpr.br:8080/rup/process/artifact/ar_sadoc.htm. Acesso em 5 de setembro de 2017 às 09:37.

+ GITHUB.com. Padrões Arquiteturais MVC x Arquitetura do Django. Disponível em:https://github.com/fga-gpp-mds/00-Disciplina/wiki/Padrões-Arquiteturais---MVC-X-Arquitetura-do-Django. Acesso em 5 de setembro de 2017 às 09:10.
+ DOCS.DJANGOPROJECT.com. FAQ: General. Disponível em: https://docs.djangoproject.com/en/1.10/faq/general/#django-appears-to-be-a-mvc-framework-but-you-call-the-controller-the-view-and-the-view-the-template-how-come-you-don-t-use-the-standard-names. Acesso em 5 de setembro de 2017 às 09:45.
+ DEPLOYMENT DIAGRAMS. Disponível em: https://www.ibm.com/support/knowledgecenter/SS5JSH_9.5.0/com.ibm.xtools.modeler.doc/topics/cdepd.html .Acesso em 5 de setembro de 2017 às 09:34.

+ TUTORIALSPOINT.com. Django Overview. Disponível em: https://www.tutorialspoint.com/django/django_overview.htm. Acesso em 5 de setembro de 2017 às 08:33.
