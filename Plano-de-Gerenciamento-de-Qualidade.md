### Histórico de Revisão

|Data|Versão|Descrição|Autor(es)|
|----|------|----------|----------|
|27/09/17|1.0|Criação do Documento|Marcelo Martins|      
|27/09/17|1.1|Disponibilização do documento|Marcelo Martins|


## 1. Introdução      
Segundo o PMBOK (2015, p.82), o gerenciamento da qualidade inclui os processos requeridos para garantir que o projeto satisfaça as necessidades encontradas. Esse documento tem como objetivo mostrar como será feito o controle de qualidade do software para conduzir o projeto de forma satisfatória às necessidades.      
## 2. O que é qualidade de software        
A qualidade de software deve ser definida e medida de forma que seja alcançada, porém há um grande problema no gerenciamento da qualidade e na engenharia devido a este termo ser ambíguo. Isso ocorre devido a qualidade não ser uma única ideia, mas sim um conceito multidimensional, pois envolve o ponto de vista das entidades e os atributos de qualidade desta. Outro fator que leva a esta ambiguidade é o fato de haver níveis diferentes de abstrações, pois uma pessoa pode estar se referindo a qualidade em um sentido mais amplo, enquanto outra pode estar se referindo a um significado mais específico(Kan, 2002).      

## 3. Métricas

### 3.1 Definições

As métricas são divididas em três categorias: métricas de produto, métricas de processo e métricas do projeto(Kan, 2002). 
* Métricas do produto descrevem as características do produto, como tamanho, complexidade, características de design, desempenho e nível de qualidade.

* Métricas de processo podem ser usadas para melhorar o desenvolvimento e manutenção de software.

* Métricas do projeto descrevem as características e a execução do projeto.

Sommerville (2008) divide as métricas de produtos em duas classes:

* Métricas dinâmicas: coletadas por medições realizadas durante a execução do programa. Ajudam a avaliar a eficiência e a confiabilidade de um programa. São medidas após o sistema ter sido implementado.

* Métricas estáticas: coletadas por medições realizadas na documentação de projeto ou código fonte do programa. Ajudam a mensurar a complexidade e a facilidade de manutenção de um sistema de software. Podem ser medidas na fase de projeto.

### 3.2 Monitoramento e Controle

O monitoramento será feito por meio das ferramentas que calculam indicadores e geram relatórios da evolução da qualidade do software, tais como: Code Climate, Pytest,django-coverage, Travis, Heroku e Github.        

|Ferramenta|Descrição|          
|------------|----------|           
Code Climate|Verifica cobertura, complexidade e duplicação de código.|       
|Pytest|Framework para a escrita de testes unitários.|     
|django-coverage|Analisador de cobertura de código.|      
|Flake8|Plugin utilizado para manter uma padronização no estilo do código.|         
|Travis|Ferramenta de integração contínua, que garante que ao adicionar mudanças a branch master, ela continue estável.|        
|Github|Plataforma de hospedagem de código-fonte, onde estarão disponibilizando feedbacks sobre os status das features em desenvolvimento, segundo o Travis e o Django-coverage.|

Com o auxílio destas ferramentas serão coletadas as seguintes medições e seus devidos níveis de aceitação:         

* **Grade Point Average (GPA):** Valor dado pela qualidade do software, dada pelo Code Climate. Seu valor varia de 0.0 a 4.0, a ferramenta disponibiliza notas individuais de cada arquivo, variando de F a A.          
* **Code Climate file grade:** São somadas as notas de cada arquivos e depois gerada uma média absoluta, que retorna uma nota de A a F, onde A é a melhor nota e F a pior.          
* **Complexidade Ciclomática:** Representa a média da complexidade ciclomática dos métodos, que é o número de caminhos independentes dentro do código. Com uma complexidade alta pode-se dizer que os métodos estão sobrecarregados e difíceis de se compreender.         
* **Duplicação de Código:** Trechos de códigos idênticos ou similares dentro de um mesmo software.        
* **Cobertura de Código:** Verificar a quantidade de código que foi testado.       

| Nome| Nível de aceitação|Justificativa|             
|-------------------|-------------|---------------|         
|GPA|>= 3.4|Servirá de base para solucionar problemas de qualidade relacionados à outras métricas definidas.|
|Code Climate file grade|>= B. C exceções. D casos. críticos.E e F nunca. |Será preferível notas B ou acima, para se manter uma qualidade de código.|           
|Complexidade Ciclomática|Se houver alta complexidade será necessário refatorar.|Os chamados “maus cheiros” indicam alta complexidade ciclomática, fazendo assim necessário a utilização da refatoração. Mantendo a complexidade ciclomática baixa, teremos um código com uma facilidade maior para mante-lo e evolui-lo.|           
|Duplicação de Código|Necessário refatoração|A remoção da duplicidade, busca deixar o código mais limpo.|          
|Cobertura de Código|>= 30% para R1. >= 90% para R2.|A cobertura de código é importante para evitar bugs que podem comprometer o software.|

## Referências
Kan, Sthepen H. Metrics and Models in Software Quality Engineering, Second Edition. Addison Wesley, 2002.