# 1. Introdução
## 1.1 Finalidade.  
<p align ="justify">Este documento tem por objetivo selecionar e demonstrar as decisões arquiteturais significativas que foram tomadas em relação ao implementação do projeto “fisCAE”, desenvolvido pelos alunos da  disciplina de Métodos de Desenvolvimento de Software, gerido pelos alunos da disciplina Gestão de Portfólios e Projetos de Software, e que possui como cliente representando o Tribunal de contas da União a senhora Marcela de Oliveira Timoteo.</p> 

## 1.2 Escopo
<p align="justify">Este artefato documenta a arquitetura a ser implementada no software e abrange assuntos relacionados à metas e restrições arquiteturais, visões de casos de uso, processos, implementação, dados e lógica além de questões de desempenho, tamanho e qualidade relacionados ao projeto fisCAE.</p>
## 1.3 Definições, Acrônimos e Abreviações
Alguns dos acrônimos, definições e abreviações usados neste documento são:	
<li>FNDE – Fundo nacional de desenvolvimento da educação.</li>   	
<li>Pnae - Programa nacional de alimentação escolar.</li>	    
<li>CAEs – Conselhos de alimentação escolar.</li>   
<li>SIGECON - Sistema de gestão de conselhos.</li>   
<li>SIGPC - Sistema de Gestão de Prestação de Contas.</li>    
<li>TCU – Tribunal de contas da união.</li>	
<li>MDS - Disciplina Métodos de Desenvolvimento de Software.</li>   	
<li>GPP - Disciplina Gestão de Portfólios e Projetos de Software.</li>

## 1.4 Referências

## 1.5 Visão Geral 

# 2. Representação da Arquitetura

# 3. Metas e Restrições da Arquitetura

## 3.1 Ambiente e Ferramentas de Desenvolvimento
O sistema será desenvolvido para funcionar em todos os navegadores web e terá comportamento responsivo, portanto adaptando-se adequadamente a navegadores desktop e mobile.
Todos os recursos do sistema deverão estar disponível em Português(Brasil).
As ferramentas de desenvolvimento serão:
    + Linguagem Python em sua última versão oficial 3.6.2;
    + Framework Django em sua última versão oficial 1.11.4.

## 3.2 Segurança
O sistema lidará com informações sensíveis que devem ter acesso restrito à Conselheiros e Fiscais do TCU, portanto, será utilizado sistema de autenticação com gerenciamento de níveis de acesso distintos para Conselheiros e Fiscais do TCU.
O sistema lidará com informações sensíveis que devem ter acesso restrito à Conselheiros e Fiscais do TCU, assim, os seguintes aspectos da segurança deverão ser cobertos:
    + Autenticação: para ter acesso aos recursos do sistema o usuário deverá logar-se utilizando senha e um identificador como e-mail ou nome de usuário cadastrado e devidamente aprovado;
    + Autorização: os níveis de acesso aos recursos irão variar de acordo com o perfil do usuário (Conselheiro ou Fiscal).


# 4. Visão de Casos de Uso 

## 4.1 Realizações de Casos de Uso

# 5. Visão Lógica 

## 5.1 Visão Geral
## 5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura

# 6. Visão de Processos

# 7. Visão de Implantação

# 8. Visão da Implementação

## 8.1 Visão Geral

## 8.2 Camadas

#### 8.2.1 Model

 
### 8.2.2 View


### 8.2.3 Template
	

# 9. Visão de Dados (opcional)

# 10. Tamanho e Desempenho 

# 11. Qualidade 

<p align="justify">O Django e sua arquitetura MTV propõe um desenvolvimento rápido, elegante e com menos uso de códigos, o que é uma grande vantagem em nosso projeto. Sua premissa, don’t repeat yourself (não se repita), possui um reaproveitamento de código onde suas classes e funções podem ser reutilizadas dentro de seu escopo. Outra grande qualidade do django é sua parte administrativa (Admin), em que fornece uma interface completa automaticamente, a partir dos models no banco de dados, que controlam e gerenciam o conteúdo.</p>