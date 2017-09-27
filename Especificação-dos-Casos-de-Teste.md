**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
20/09/2017 | 1.0      | Estrutura inicial  | Marcelo 
22/09/2017 | 1.1      | Checklist  | Henrique, Ramon, Eduardo, Amanda e Mônica
22/09/2017 | 1.2      | Acessar Documentos  | Henrique, Matheus C, Matheus C, Luis Bruno
22/09/2017 | 1.3      | Usuário  | Henrique, Hugo, José, Miguel
# Sumário

1. [Introdução](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#1introdu%C3%A7%C3%A3o) 

2. [UC01 - Manter Usuário]() 

3. [UC02 - Manter checklist](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#3-uc02-manter-checklist)     
 3.1. [TC 01 - Sucesso ao pesquisar escola](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-01---sucesso-ao-pesquisar-escola)     
 3.2. [TC 02 - Falha ao pesquisar escola](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-02---falha-ao-pesquisar-escola)  
 3.3. [TC 03 - Sucesso ao responder uma questão do checklist](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-03---sucesso-ao-responder-uma-quest%C3%A3o-do-checklist)  
 3.4. [TC 04 - Falha ao responder uma questão do checklist](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-04---falha-ao-responder-uma-quest%C3%A3o-do-checklist)  
 3.5. [TC 05 - Sucesso ao consultar um checklist preenchido](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-04---sucesso-ao-consultar-um-checklist-preenchido)  
# UC01 Manter Usuário

## TC01-preencher formulário de registro corretamente

<h5>1. descrição</h5>

o usuário irá preencher todos os dados do formulário que são obrigatórios e com os dados apropriados para aquele campo.

<h5>2. pré-condições</h5>

o usuário deverá acessar a pagina de registro.

<h5>3. pós-condições</h5>

o usuário deve conseguir submeter os dados e ser redirecionado para a pagina de login.

<h5>4. dados necessarios</h5>

nome de usuário,nome,email,cpf,uf,município,bairro,senha.

## TC02-preencher formulário de registro incorretamente

<h5>1. descrição</h5>

o usuário irá submeter o registro com algum campo obragatório sem estar preenchido

<h5>2. pré-condições</h5>

o usuario deverá acessar a pagina de registro

<h5>3. pós-condições</h5>

a pagina deve pedir para que preencha os campos obrigatórios que não foram preenchidos

<h5>4. dados necessarios</h5>

nome de usuário,nome,email,cpf,uf,município,bairro,senha.

## TC03-preencher login corretamente

<h5>1. descrição</h5>

o usuário irá preencher os campos de login com algum usuário registrado no banco de dados.

<h5>2. pré-condições</h5>

o usuario deverá acessar a pagina de login e ter feito um registro antes.

<h5>3. pós-condições</h5>

o usuário será redirecionado para uma pagina que exibirá um campo no qual aquele usuário está registrado ex.: nome,email etc.

<h5>4. dados necessarios</h5>

nome de usuario e senha.

## TC04-preencher login incorretamente


<h5>1. descrição</h5>

o usuário irá preencher os campos de login com um usuário que não está registrado no banco de dados.

<h5>2. pré-condições</h5>

o usuario deverá acessar a pagina de login e ter feito um registro antes.

<h5>3. pós-condições</h5>

o usuário será redirecionado para a mesma página e não terá feito login.

<h5>4. dados necessarios</h5>

nome de usuario e senha.

## TC05-inserir dados incorretos para o tipo especificado.


<h5>1. descrição</h5>

o usuário irá preencher algum campo com o tipo que não é para ser inserido naquele campo ex.: inserir um dado de caracter onde só é permitido numero.

<h5>2. pré-condições</h5>

o usuario deverá acessar a página de login ou registro.

<h5>3. pós-condições</h5>

o usuário não conseguirá preencher o campo.

<h5>4. dados necessarios</h5>

nome de usuário,nome,email,cpf,uf,município,bairro ou senha.

# UC02 Manter Checklist

## 1.Introdução
Este documento tem como objetivo relatar e documentar os testes realizados no desenvolver da solução do projeto FisCAE

### TC 01 - Sucesso ao pesquisar escola
_**Descrição:**_    
Esse caso de teste verificará se a escola foi pesquisada corretamente.

_**Pré-Condições:**_
* O membro do conselho deve estar logado no sistema;  
* Selecionar a opção iniciar visita;        
* Preencher de forma válida o campo de texto referente ao nome da escola.

_**Pós-Condições:**_
* O membro do conselho será capaz de prosseguir e iniciar de fato o checklist.

_**Dados Necessários:**_
* Nome da escola.

### TC 02 - Falha ao pesquisar escola
_**Descrição:**_   
Esse caso de teste verificará se a escola não foi pesquisada corretamente.

_**Pré-Condições:**_
* O membro do conselho deve estar logado no sistema;
* Selecionar a opção iniciar visita;
* Preencher de forma inválida ou não preencher de forma alguma o nome da escola.

_**Pós-Condições:**_
* O sistema indica que o nome da escola não foi inserido de forma correta e mantém o membro do conselho na página de consulta da escola.

_**Dados Necessários:**_
* Nome da escola.

### TC 03 - Sucesso ao responder uma questão do checklist
_**Descrição:**_     
Esse caso de teste verificará se uma questão do checklist foi respondida de forma correta.

_**Pré-Condições:**_
* O membro do conselho deve estar logado no sistema;
* Selecionar a opção iniciar visita;
* Preencher de forma válida o nome da escola;
* Deve responder de forma correta a questão, inserindo um texto válido ou selecionando um checkbox válido.

_**Pós-Condições:**_
* O membro do conselho é capaz de prosseguir para a próxima questão ou encerrar o checklist caso o teste seja aplicado na última questão.

_**Dados Necessários:**_
* Resposta à questão.

### TC 04 - Falha ao responder uma questão do checklist
_**Descrição:**_
* Esse caso de uso verificará se uma questão do checklist não foi respondida corretamente.

_**Pré-Condições**_
* O membro do conselho deve estar logado no sistema;
* Selecionar a opção iniciar visita;
* Preencher de forma válida o nome da escola;
* Selecionar um checklist dentre os três apresentados;
* Preencher de forma inválida a resposta de uma questão.

_**Pós-Condições**_
* Uma mensagem é apresentada ao membro do conselho informando que que a questão foi respondida de forma incorreta;
* O membro não consegue concluir o checklist até corrigir o erro.

_**Dados necessários:**_   
* Resposta à questão.

### TC 05 - Sucesso ao consultar um checklist preenchido.
_**Descrição:**_   
Esse caso de teste verificará se o checklist foi consultado e visualizado corretamente.

_**Pré-Condições:**_
* O membro do conselho deve estar logado no sistema;
* Selecionar a opção consultar checklist;
* Preencher de forma válida o campo de texto referente ao nome da escola;
* Escolher o checklist desejado.

_**Pós-Condições:**_         
* O membro do conselho será capaz de visualizar os dados referentes ao checklist bem como as questões e respostas anteriormente preenchidas para o mesmo.

_**Dados Necessários:**_   
* Nome da escola.

# UC10 Manter relatórios

### TC01 - Falha ao enviar arquivo     

_**Descrição:**_       

Esse caso de teste analisa a falha ao enviar um relatório, por não ser do formato pdf.        
 
_**Pŕe-condições:**_      
* O usuário deve estar conectado à internet.     
* O membro do conselho deve estar logado no sistema.    
* Acessar uma das opções: inserir ou alterar relatório.    
_**Pós-condições:**_     

* O sistema deve mostrar uma mensagem de erro informando que o formato do arquivo não é válido, e recarregar a página.    

_**Dados necessários:**_     
* Um arquivo diferente do formato pdf.     

### TC02 - Sucesso ao enviar arquivo     

_**Descrição:**_       

Esse caso de teste verifica o sucesso ao enviar um arquivo no formato correto (pdf).     
 
_**Pŕe-condições:**_      
* O usuário deve estar conectado à internet.     
* O membro do conselho deve estar logado no sistema.    
* Acessar uma das opções: inserir ou alterar relatório.     

_**Pós-condições:**_     

* O sistema deve mostrar uma mensagem de sucesso ao enviar o arquivo. Além disso, o novo arquivo enviado deve estar disponível para visualização/edição/exclusão.

_**Dados necessários:**_     
* Um arquivo no formato pdf.     

### TC03 - Visualizar arquivo        

_**Descrição:**_       

Esse caso de teste verificará a abertura de um arquivo já enviado ao sistema.     
 
_**Pŕe-condições:**_      
* O usuário deve estar conectado à internet.     
* O membro do conselho deve estar logado no sistema.    
* Acessar a opção Visualizar relatório.     
* Ter relatórios já enviados ao sistema.     

_**Pós-condições:**_     

* O sistema deve carregar uma página com o arquivo no formato pdf selecionado em modo de visualização.

_**Dados necessários:**_     
* Nenhum.     



# UC15 Acessar Documentos

## TC01

## TC02
