| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 05/09/2017 | 0.1 | Criação do documento e template | Amanda Bezerra |
| 06/09/2017 | 0.2 | Adição de conteúdo aos tópicos 4 e 13 | Amanda Bezerra |
| 06/09/2017 | 0.3 | Adição dos conteúdos dos tópicos 1 e 7 | Mônica Galvão |
| 06/09/2017 | 0.4 | Adição de conteúdo ao tópico 6 |José Aquiles|
| 12/09/2017 | 0.5 | Adição de conteúdo ao tópico 12 | Luis Bruno |
| 21/09/2017 | 0.6 | Adição de conteúdo ao tópico 2 | Luis Bruno |
| 23/09/2017 | 0.7 | Adição de conteúdo ao tópico 11 | José Aquiles |

# 1.Introdução
## 1.1 Finalidade. 
<p align="justify">Este artefato tem por objetivo documentar as especificações suplementares e requisitos funcionais e não funcionais relacionados à aplicação FisCAE, que será desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software do segundo semestre de 2017 e tem como cliente o Tribunal de Contas da União.</p> 

## 1.2 Escopo. 
<p align="justify"> Este artefato parte da proposta de solução a ser implementada em nosso  software para documentar os requisitos não funcionais, abrangendo assuntos relacionados às funcionalidades não utilizáveis como desempenho e qualidade.</p>
 

## 1.3 Definições, Acrônimos e Abreviações
Alguns dos acrônimos, definições e abreviações usados neste documento são:       
+ CAE - Conselho Alimentar educacional.          
+ TCU - tribunal de contas da união.       
+ PNAE - programa nacional de alimentação escolar.   
+ MDS - disciplina Métodos de Desenvolvimento de Software.      
+ GPP - disciplina Gestão de Portfólios e Projetos de Software.      
+ MTV - Arquitetura padrão Model template view.       
+ HTML - HyperText Markup Language, linguagem padrão para construção de páginas web.      
+ UX - User Experience, refere-se à experiência do usuário ao usar a aplicação, como por exemplo uma interface amigável e conforto visual.       

## 1.4 Referências
+ Documento de visão: https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-vis%C3%A3o
+ Documento de Arquitetura: https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Documento-de-arquitetura
+ cartilha do PNAE: http://portal.tcu.gov.br/main.jsp?lumPageId=8A8182A25B4A7A25015B5E1770516ECC&previewItemId=8A8182A25B4A7A25015B5E21D1AA2BB0&lumItemId=8A8182A25B4A7A25015B5E21D1CD2BB4
+ nuvem cívica: https://github.com/AppCivicoPlataforma/AppCivico

## 1.5 Visão Geral
<p align="justify"> O documento segue a seguinte organização:  na próxima seção  serão listados os requisitos de usabilidade da aplicação; na terceira seção  os requisitos de confiabilidade; na seção de número 4 os requisitos de desempenho da solução; na quinta seção estão especificados os requisitos de suportabilidade; na sexta as restrições de design são expostas já nas seções 7 e 8 estão listados os requisitos de sistema de ajuda e suporte; na nona seção define-se as interfaces do sistema; na décima  seção estão as observações legais perante ao software e por último, os padrões aplicáveis ao software são descritos.</p>


## 2. Funcionalidade

| Requisitos funcionais (Identificador e nome)                         	|
|----------------------------------------------------------------------	|
| RF001 - Incluir planejamento de atividades (visitas, reuniões, etc.) |
| RF002 - Incluir plano de ação |
| RF003 - Alterar plano de ação |
| RF004 - Excluir plano de ação |
| RF005 - Agendar evento (visita ou reunião) |
| RF006 - Incluir relatório |
| RF007 - Alterar relatório |
| RF008 - Excluir relatório |
| RF009 - Solicitar relatório (membro do TCU) |
| RF010 - Receber relatório (membro do TCU) |
| RF011 - Gerar parecer conclusivo |
| RF012 - Incluir checklist |
| RF013 - Alterar checklist |
| RF014 - Excluir checklist |
| RF015 - Incluir denúncia |
| RF016 - Receber denúncia (membro do TCU) |
| RF017 - Incluir regime interno |
| RF018 - Acessar Cartilha |
| RF019 - Receber denúncia (membro do TCU) |
| RF020 - Realizar login com id e senha (membro do conselho e do TCU) |

# 3. Usabilidade.  

## 3.1 Facilidade de Acesso.  
<p align="justify">Os membros da CAEs com a posse de um cadastro efetivo no FisCAE, facilmente podem obter acesso a todos os recursos de fiscalização e integração com o FNDE e TCU de forma intuitiva e sem a necessidade de um treinamento prévio, para o desempenho de suas funções.</p>

## 3.2 Recursos de Usabilidade.   

<p align="justify">Programado para o melhor acompanhamento de fiscalização pelos conselheiros, o FisCAE, contará apenas com recursos otimizados e úteis para seus usuários, contando com todos os padrões necessários, e a maior facilidade de uso do Web App.</p>

# 4. Confiabilidade.    
  
## 4.1 Disponibilidade
<p align="justify">
O sistema deve funcionar 24 horas por dia e todos os dias da semana. Sua única restrição de disponibilidade é o acesso à internet, portanto, desde que o dispositivo possua uma conexão com a internet, todos os recursos e dados devem estar disponíveis.
</p>

## 4.2 Armazenamento de Dados
<p align="justify">
Os dados inseridos pelos os usuários devem ser armazenados em banco de dados de forma consistente garantindo que não haja necessidade de recadastrar os mesmos dados.
</p>

## 4.2 Exatidão
<p align="justify">
Todos os dados apresentados aos usuários devem estar corretos.
</p>

## 4.3 Segurança e Privacidade
<p align="justify">
O sistema deve assegurar a privacidade dos possíveis dados pessoais do usuário inseridos no sistema, como por exemplo, sua senha.
execução de um Programa nacional de grande porte, o sistema deve garantir que qualquer denúncia encaminhada e/ou elaborada através do sistema não possa ser acessada por terceiros, tendo seu acesso restrito ao autor e órgão ou fiscal competente que receberá a denúncia.
</p>

## 4.3 Falhas
<p align="justify">
A ocorrência de falhas deve ser mínima e caso ocorram o tempo médio de reparo não deve ultrapassar 12h, tanto para falhas leves quanto críticas
</p>

# 5. Desempenho    

<li>O software deverá suportar no mínimo 150 conexões simultâneas;</li>
<li>Os dados deverão ser carregados em no máximo 4 segundos após a requisição;</li>
<li>A página deverá ser carregada em sua totalidade em no máximo 5 segundos;</li>

## 5.1 Requisito de Desempenho   

# 6. Suportabilidade

## 6.1 nuvem cívica
<p align="justify">será utilizado a api da nuvem cívica no qual tem informações georreferenciadas sobre escolas públicas de todo país providas do Censo Escolar Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (INEP). </p>
  
# 7. Restrições de Design    

## 7.1 Aparência Geral

<p align="justify">A aplicação deve possuir um conceito simples e intuitivo que seja de fácil acesso a qualquer usuário visto que não será ministrado treinamentos para o uso da ferramenta e o mesmo poderá ser utilizado por pessoas que não possuem muita afinidade com as tecnologias. </p>

## 7.2 Responsividade

<p align="justify">A interface deverá possuir recursos para se adaptar a qualquer tamanho de tela tornando a experiência do usuário mais agradável. </p>

## 7.3  Economia de Recursos 

<p align="justify">A aplicação deve ser leve e econômica em  processamento visto que será utilizada para fazer o check-list durante a visita escolar e dependerá de  recursos de internet diversos e por vezes,instáveis. </p>

# 8. Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line

# 9. Componentes Comprados 
<p align="justify">Será utilizado um servidor para a hospedagem do software que será definido de forma que  melhor atenda as necessidades do sistema com menor custo.</p>

# 10. Interfaces

## 10.1 Interfaces de Usuário

+ Tela onde o usuário pode fazer Login.          
+ Tela onde existem funcionalidades que, o membro do conselho pode usar para manter seu plano de ação.       
+ Tela onde existem funcionalidades que, o membro do conselho pode usar para manter as atividades dentro do plano de ação.   
+ Tela onde existem funcionalidades que, o membro do conselho pode usar para manter seus checklists      
+ Tela onde existem funcionalidades que, o membro do conselho pode usar para manter seus relatórios.      
+ Tela onde existem funcionalidades que, o membro do conselho pode usar para manter o parecer conclusivo.       
+ Tela onde existem funcionalidades que, o membro do conselho pode usar para realizar denúncias.     
+ Tela onde existem funcionalidades que, o membro do conselho pode usar para manter o regimento interno
+ Tela onde existem funcionalidades que, o membro do TCU pode usar para solicitar e receber relatórios e receber denúncias.

## 10.2 Interfaces de Hardware

+ Smartphones.         
+ Tablets.
+ Computadores Notebooks.
+ Computadores Desktop.

## 10.3 Interfaces de Software

+ Navegador Web Google Chrome 61.0.3163.79         
+ Navegador Web Mozilla Firefox 55.0.3

## 10.4 Interfaces de Comunicações

+ Wi-Fi        
+ Internet Móvel

# 11. Requisitos de Licenciamento
<p>MIT License</p>
</br>
<p>Copyright (c) 2017 FGA (GPP/MDS)</p>
</br>
<p> Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:</p>
<p>The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.</p>
<p>THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.</p>


# 12. Observações Legais, de Direitos Autorais 
<p>Este arquivo é parte do programa FisCAE.</p>
<p>FisCAE é um software livre; você pode redistribuí-lo e/ou 
    modificá-lo dentro dos termos da Licença Pública Geral GNU como 
    publicada pela Fundação do Software Livre (FSF); na versão 3 da 
    Licença, ou (a seu critério) qualquer versão posterior.</p>
<p>Este programa é distribuído na esperança de que possa ser  útil, 
    mas SEM NENHUMA GARANTIA; sem uma garantia implícita de ADEQUAÇÃO
    a qualquer MERCADO ou APLICAÇÃO EM PARTICULAR. Veja a
    Licença Pública Geral GNU para maiores detalhes.</p>
<p>Você deve ter recebido uma cópia da Licença Pública Geral GNU junto
    com este programa, Se não, veja <a href="http://www.gnu.org/licenses/">http://www.gnu.org/licenses/</a>. </p>

# 13. Padrões Aplicáveis 
## 13.1 Documentação
<p align="justify">
Toda documentação externa do sistema deve estar em conformidade com os padrões do RUP.
</p>