# Sumário

1. [Introdução](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#1introdu%C3%A7%C3%A3o) 

2. [UC01 - Manter Usuário]() 

3. [UC03 - Manter checklist](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#3-uc02-manter-checklist)     
 3.1. [TC 01 - Sucesso ao pesquisar escola](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-01---sucesso-ao-pesquisar-escola)     
 3.2. [TC 02 - Falha ao pesquisar escola](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-02---falha-ao-pesquisar-escola)  
 3.3. [TC 03 - Sucesso ao responder uma questão do checklist](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-03---sucesso-ao-responder-uma-quest%C3%A3o-do-checklist)  
 3.4. [TC 04 - Falha ao responder uma questão do checklist](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-04---falha-ao-responder-uma-quest%C3%A3o-do-checklist)  
 3.5. [TC 05 - Sucesso ao consultar um checklist preenchido](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-04---sucesso-ao-consultar-um-checklist-preenchido)  

## 1.Introdução
Este documento tem como objetivo relatar e documentar os testes realizados no desenvolver da solução do projeto FisCAE

## 2. UC01 Manter Usuário

## 3. UC02 Manter Checklist     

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

### 4. UC15 Acessar Documentos
