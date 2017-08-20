# 1.Introdução
### 1.1 Propósito
Esse documento tem por objetivo discorrer e expor e direcionar as nuances do desenvolvimento do projeto “De olho na merenda”.
### 1.2 Escopo
Esse projeto tem por objetivo criar um canal de comunicação eficiente entre os conselheiros alimentares escolares (CAEs) e os fiscais do Tribunal de Contas da União. (TCU) a fim de otimizar o processo de fiscalização do uso de verbas destinadas à merenda escolar evitando fraudes e a má qualidade do serviço prestado.
O Programa Nacional de alimentação Escolar (PNAE) responsável por repassar as verbas destinadas a merenda das escolas públicas brasileiras e regulamentar esse processo, enfrenta problemas tais como a logística de fiscalizar o uso correto do valor repassado tendo em vista que moramos em um país de dimensões continentais. Para tanto, fora criado um grupo de conselheiros em cada escola (CAEs) a fim de tentar amenizar esses problemas. Atualmente é feito por meio de uso de cartilhas e denúncias regulares, por telefone e etc.
A solução requisitada e proposta no nosso software a ser implementado, deve facilitar a comunicação e as possíveis denúncias de irregularidades no que diz respeito ao uso da verba destinada à merenda escolar no Brasil. O canal de comunicação deve ser confiável e vai interligar os conselhos alimentares escolares àos fiscais responsáveis pelas auditorias do TCU, sendo aberto também a sociedade civil.      
### 1.3 Definições, acrônimos e abreviações
Alguns dos acrônimos, definições e abreviações usados neste documento são:
	
	FNDE 	– Fundo nacional de desenvolvimento da educação.
	
	Pnae 	-Programa nacional de alimentação escolar.
	
	CAEs 	– Conselhos alimentares escolares.
	
	TCU 	– Tribunal de contas da união.
	
	MDS 	- disciplina Métodos de Desenvolvimento de Software.
	
	GPP 	- disciplina Gestão de Portfólios e Projetos de Software.
### 1.4 Referências
	
Cartilha 	Pnae 	http://portal.tcu.gov.br/main.jsp?lumPageId=8A8182A25B4A7A25015B5E1770516ECC&previewItemId=8A8182A25B4A7A25015B5E21D1AA2BB0&lumItemId=8A8182A25B4A7A25015B5E21D1CD2BB4 	 	
### 1.5 Visão geral
Este documento tem por objetivo detalhar as características do projeto “ DE OLHO NA MERENDA” e do software a ser produzido a partir da análise da problemática a ser solucionada.
Sendo assim a primeira parte do documento especifica problema a ser solucionado bem como as ferramentas necessárias para resolvê-lo.

# 2.Posicionamento
### 2.1 Oportunidade de Negócios
[Faça uma breve descrição da oportunidade de negócios atendida por este projeto.]
### 2.2 Descrição do Problema 
----------|-------------
----------|-------------        
O problema é|dificuldade na fiscalização da execução do PNAE.    
Cujo impacto é|evasão escolar, queda no desempenho escolar.      
Uma boa solução seria|Uma ferramenta que auxilie nas atividade de fiscalização e facilite a comunicação entre as entidades envolvidas.  
Para|TCU.   
Que|Deseja melhorar o processo de fiscalização da execução do PNAE.  
O|De olho na merenda.   
Que|Proporciona um canal de comunicação entre os CAEs e o TCU/FNDE.    
Diferente da|Forma tradicional manual       
Nosso produto|Diminui a burocracia na comunicação por ser um canal direto entre os CAEs e o TCU/FNDE sem necessidade de um intermediário.   


# 3.Descrições dos Envolvidos e dos Usuários
## 3.1 Demografia dos Mercados
Existem mais de 80 mil conselheiros da alimentação escolar espalhados pelo Brasil que acompanham a execução do PNAE para garantir que os recursos financeiros dedicados à merenda escolar sejam devidamente aproveitados.
Atualmente os conselheiros utilizam métodos manuais pouco eficientes frente à grande necessidade do TCU de controlar os recursos públicos  para realizar suas funções.

### 3.2 Resumo dos envolvidos      

Nome | Descrição| Responsabilidades
----------|-------|-------------        
Equipe de Desenvolvimento|Estudantes da disciplina de Métodos de Desenvolvimento de Software da Universidade de Brasília |Documentar e desenvolver o software de fiscalização de merendas escolares      
Equipe de gestão de projeto|Estudantes da disciplina de gestão de portfólios e projetos de software|Documentar e gerir a equipe de desenvolvimento     
Equipe de avaliação e suporte|Professor e Coaches das disciplinas MDS e GPP|Avaliar e auxiliar as equipes de   gestão e desenvolvimento    
Clientes|Representantes do TCU|Prover as informações para o levantamento de requisitos.

### 3.3 Resumo dos Usuários

Nome | Descrição| Responsabilidades
----------|-------|-------------        
CAE|Composto por representantes da sociedade civil, trabalhadores da educação e pais de alunos|Responsável pelo levantamento de dados relacionados a qualidade da merenda escolar e comunicação com o TCU e FNDE.   
TCU|Composto de membros do TCU|Recebimento de dados e comunicação com CAE

### 3.4 Ambiente do Usuário

[Descreva o ambiente de trabalho do usuário-alvo.]    

### 3.5 Perfis dos Envolvidos     

####   3.5.1 Equipe de Gestão de Projeto

----------|-------------
----------|-------------     
Representantes | Henrique Lopes Dutra, Hugo da Silva de Freitas Catarino, Marcelo Martins de Oliveira Matheus Henrique Sousa Costa, Ramon Silva Sales.      
Descrição | Gerentes de projeto    
Tipo | Grupo de estudantes matriculados na disciplina Gestão de Portfólio e Projetos de Software da Universidade de Brasília    
Responsabilidades | Planejar, documentar, gerir e organizar a equipe de desenvolvimento durante o projeto.     
Critérios de Sucesso | Gerir a equipe de desenvolvimento por meio das metodologias de software a fim de entregar o produto final com qualidade e dentro do prazo estipulado.     
Envolvimento | Alto.     
Produtos Liberados | -    
Comentários / Problemas | Prazos de entregas curtos.     


####   3.5.2 Equipe de Métodos de Desenvolvimento de Software

----------|-------------
----------|-------------     
Representantes | Amanda Bezerra da Silva, Eduardo Júnio Veloso Rodrigues, José Aquiles Guedes de Rezende, Luís Bruno Fidelis Gomes, Mateus Augusto Sousa e Silva, Miguel Siqueira Santos, Mônica Karoline Silva Galvão.     
Descrição | Desenvolvedores        
Tipo | Grupo de estudantes matriculados na disciplina Métodos de Desenvolvimento de Software da Universidade de Brasília    
Responsabilidades | Documentar e desenvolver o software.         
Critérios de Sucesso | Aplicar as metodologias de desenvolvimento de software afim de se obter um produto que satisfaça as necessidades do cliente com qualidade e dentro do prazo estipulado.    
Envolvimento | Alto.     
Produtos Liberados | -    
Comentários / Problemas | Prazos de entregas curtos.     

## 3.6 Perfis dos Usuários     

### 3.6.1 <Nome do usuário>     
 
----------|-------------
----------|-------------     
Representante | [Quem é o representante do usuário no projeto? (Opcional  se estiver documentado em outro lugar.)]     
Descrição | [Uma breve descrição do tipo de usuário.]     
Tipo | [Qualifique a experiência do usuário].     
Responsabilidades | [Liste as principais responsabilidades do usuário no que diz respeito ao sistema que está sendo desenvolvido].     
Critérios de sucesso | [Como o usuário define o sucesso?].     
Envolvimento | [Como o usuário está envolvido no projeto?].     
Produtos Liberados | [O usuário produz algum produto que é liberado? Em caso positivo, para quem?].     
Comentários / Problemas |  [Problemas que interferem no sucesso e quaisquer outras informações relevantes devem ser especificados aqui.]     

## 3.7 Principais Necessidades dos Usuários ou dos Envolvidos

[Liste os principais problemas com as soluções existentes conforme o ponto de vista do envolvido. Esclareça as seguintes questões referentes a cada problema:     
• Quais são as causas deste problema?     
• Como ele está sendo resolvido agora?     
• Que soluções o envolvido ou o usuário deseja?]     

Necessidade | Prioridade | Preocupações | Solução Atual | Soluções Propostas     
-- | -- | -- | -- | --              
Transmitir mensagens | - | - | - | -     

## 3.8 Alternativas e Concorrência     
[Identifique as alternativas disponíveis consideradas pelos envolvidos. Liste todas as opções conhecidas que a concorrência oferece ou que podem se tornar disponíveis. Inclua os principais pontos fortes e pontos fracos de cada concorrente segundo o ponto de vista do envolvido ou do usuário final.]     
### 3.8.1 _aCompetitor_     
### 3.8.2 _anotherCompetitor_     

# 4 Visão Geral do Produto     
[Esta seção fornece uma visão de nível superior dos recursos, interfaces com outros aplicativos e configurações de sistemas do produto.].     

## 4.1  Perspectiva do Produto     
[Esta subseção do documento Visão analisa o produto em relação a outros produtos relacionados e ao ambiente do usuário. Se o produto for independente e totalmente auto-suficiente, exponha isso aqui].     

## 4.2 Resumo dos Recursos     
[Resuma os principais benefícios e recursos que o produto fornecerá].     

### Sistema de suporte ao cliente    

Benefício para o Cliente | Recursos de Suporte    
-- | --     
Benefício 1 | -     
Benefício 2 | -     
Benefício 3 | -    

## 4.3  Suposições e Dependências    

## 4.4  Custos e Preços    

## 4.5  Licenciamento e Instalação    

# 5 Recursos do Produto    





  