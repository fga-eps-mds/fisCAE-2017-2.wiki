**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
20/09/2017 | 1.0      | Estrutura inicial  | Marcelo 
22/09/2017 | 1.1      | Checklist  | Henrique, Ramon, Eduardo, Amanda e Mônica
22/09/2017 | 1.2      | Acessar Documentos  | Henrique, Matheus C, Matheus C, Luis Bruno
22/09/2017 | 1.3      | Usuário  | Henrique, Hugo, José, Miguel
# Sumário

1. [Introdução](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#1introdu%C3%A7%C3%A3o) 

2. [UC01 - Manter Usuário](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#uc01-manter-usu%C3%A1rio) 

3. [UC02 - Manter checklist](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Especifica%C3%A7%C3%A3o-dos-Casos-de-Teste#tc02---preencher-formul%C3%A1rio-de-registro-incorretamente)     
 3.1. [TC 01 - Sucesso ao pesquisar escola](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-01---sucesso-ao-pesquisar-escola)     
 3.2. [TC 02 - Falha ao pesquisar escola](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-02---falha-ao-pesquisar-escola)  
 3.3. [TC 03 - Sucesso ao responder uma questão do checklist](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-03---sucesso-ao-responder-uma-quest%C3%A3o-do-checklist)  
 3.4. [TC 04 - Falha ao responder uma questão do checklist](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-04---falha-ao-responder-uma-quest%C3%A3o-do-checklist)  
 3.5. [TC 05 - Sucesso ao consultar um checklist preenchido](https://github.com/fga-gpp-mds/fisCAE-2017-2/wiki/Relat%C3%B3rio-de-Execu%C3%A7%C3%A3o-dos-Casos-de-Teste#tc-04---sucesso-ao-consultar-um-checklist-preenchido)   

## 1.Introdução
Este documento tem como objetivo relatar e documentar os testes realizados no desenvolver da solução do projeto FisCAE

# UC01 Manter Usuário

## TC01 - Preencher formulário de registro corretamente

<h5>1. Descrição</h5>

O usuário irá preencher todos os dados do formulário que são obrigatórios e com os dados apropriados para aquele campo.

<h5>2. Pré-condições</h5>

O usuário deverá acessar a pagina de registro.

<h5>3. Pós-condições</h5>

O usuário deve conseguir submeter os dados e ser redirecionado para a pagina de login.

<h5>4. Dados necessários</h5>

Nome de usuário, nome, e-mail, CPF, UF, município, bairro, senha.

## TC02 - Preencher formulário de registro incorretamente

<h5>1. Descrição</h5>

O usuário irá submeter o registro com algum campo obrigatório sem estar preenchido

<h5>2. Pré-condições</h5>

O usuário deverá acessar a página de registro

<h5>3. Pós-condições</h5>

A página deve pedir para que preencha os campos obrigatórios que não foram preenchidos

<h5>4. Dados necessários</h5>

Nome de usuário, nome, e-mail, CPF, UF, município, bairro, senha.

## TC03 - Preencher login corretamente

<h5>1. Descrição</h5>

O usuário irá preencher os campos de login com algum usuário registrado no banco de dados.

<h5>2. Pré-condições</h5>

O usuário deverá acessar a página de login e ter feito um registro antes.

<h5>3. Pós-condições</h5>

O usuário será redirecionado para uma pagina que exibirá um campo no qual aquele usuário está registrado ex.: nome, e-mail etc.

<h5>4. Dados necessários</h5>

Nome de usuário e senha.

## TC04 - Preencher login incorretamente


<h5>1. Descrição</h5>

O usuário irá preencher os campos de login com um usuário que não está registrado no banco de dados.

<h5>2. Pré-condições</h5>

O usuário deverá acessar a página de login e ter feito um registro antes.

<h5>3. Pós-condições</h5>

O usuário será redirecionado para a mesma página e não terá feito login.

<h5>4. Dados necessários</h5>

Nome de usuário e senha.

### TC05 - Inserir dados incorretos para o tipo especificado.


<h5>1. Descrição</h5>

O usuário irá preencher algum campo com o tipo que não é para ser inserido naquele campo ex.: inserir um dado de caracter onde só é permitido numero.

<h5>2. Pré-condições</h5>

O usuário deverá acessar a página de login ou registro.

<h5>3. Pós-condições</h5>

O usuário não conseguirá preencher o campo.

<h5>4. Dados necessários</h5>

Nome de usuário, nome, e-mail, CPF, UF, município, bairro ou senha.

# UC02 Manter Checklist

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


# UC03 Acessar Cartilha

### TC01 - Acesso à cartilha    

_**Descrição:**_    
* Esse caso de teste verifica o acesso à página da cartilha com sucesso.

_**Pré-condições:**_    
* O usuário deve ir na opção acessar cartilha.    

_**Pós-condições:**_    
* O sistema deve abrir uma página com a cartilha aberta em modo de visualização com a opção de baixar a mesma.    

_**Dados necessários:**_    
* Nenhum.    

### TC02 Falha ao baixar a cartilha     

_**Descrição:**_    
* <p align=justify>Esse caso de teste verifica o comportamento do sistema quando há tentativa de fazer o download da cartilha, mas não há conexão.</p>     

_**Pré-condições:**_    
* O usuário deve ir na opção acessar cartilha.    
* O usuário deve clicar em Baixar Cartilha.     

_**Pós-condições:**_    
* O sistema deve mostrar uma mensagem de erro de conexão e recarregar a página.     

_**Dados necessários:**_    
* Nenhum.   

# UC04 Gerar Parecer Conclusivo

### TC01 - Falha ao preencher as questões 

_**Descrição:**_    
* Esse caso de teste verifica as validações dos campos das questões. Para isso, alguns campos não devem ser preenchidos.  

_**Pré-condições:**_    
* O usuário deve estar conectado à internet.     
* O membro do conselho deve estar logado.    
* Acessar a opção "Gerar Parecer Conclusivo".    

_**Pós-condições:**_    
* <p align=justify>O sistema deve mostrar mensagem de erro no campo que está incorreto ou faltando. Enquanto o campo não for preenchido, não deve ser possível prosseguir com o formulário.</p>     

_**Dados necessários:**_    
* Nenhum.    

### TC02 - Submeter Parecer Conclusivo com sucesso.

_**Descrição:**_    
* Esse caso de teste verifica o envio de um Parecer Conclusivo com sucesso.   

_**Pré-condições:**_    
* O usuário deve estar conectado à internet.     
* O membro do conselho deve estar logado.    
* Acessar a opção "Gerar Parecer Conclusivo".    

_**Pós-condições:**_    
* <p align=justify>O sistema deve mostrar uma página com as questões. Após responder corretamente, é permitido clicar em "Próximo", onde aparece outro campo a ser preenchido: “Membros do conselho que estão presentes:”. Clicar em "Sim" quando aparecer "Confirmar e enviar Parecer Conclusivo?" para confirmar o envio.</p>     

_**Dados necessários:**_    
* Questões.         

### TC03 - Não enviar Parecer Conclusivo
_**Descrição:**_    
* Esse caso de teste verifica a mensagem de aviso do sistema ao não confirmar o envio do Parecer Conclusivo.     

_**Pré-condições:**_    
* O usuário deve estar conectado à internet.     
* O membro do conselho deve estar logado.    
* Acessar a opção "Gerar Parecer Conclusivo".    
* Responder as questões do Parecer e clicar em "Próximo".     
* Informar membros do conselho presentes.     

_**Pós-condições:**_    
* <p align=justify>Clicar em "Não" quando aparecer "Confirmar e enviar Parecer Conclusivo?". Espera-se que o sistema mostre uma mensagem ressaltando a importância do envio do Parecer Conclusivo. Além disso, espera-se que o sistema salve o que for preenchido e indique ao membro do conselho que a tarefa está pendente.</p>     

_**Dados necessários:**_    
* Questões.    

# UC05 Agendar Reunião    

### TC01 - Falha na inclusão de Reunião    

_**Descrição:**_     
* <p align=justify>Esse caso de teste verifica a validação dos campos. Para isso, deve-se preencher os campos incorretamente (letras em campos de números) ou deixar alguns campos em branco.</p>     

_**Pré-condição:**_     
* O usuário deve estar conectado à internet.     
* O membro do conselho deve estar logado.     
* Acessar "Agendar nova reunião" em "Agendar Evento".     

_**Pós-condições:**_      
* <p align=justify>O sistema deve mostrar os campos Local, Data, Horário e Observações/Tema. Estes campos devem ser preenchidos incorretamente ou devem ser deixados em branco. Espera-se que o sistema informe ao usuário que há campos que precisam ser preenchidos/corrigidos.</p>     

_**Dados necessários:**_     
* Nenhum.     

### TC02 - Agendar Reunião com sucesso     

_**Descrição:**_     
* Esse caso de teste verifica o agendamento de uma reunião com sucesso.     

_**Pré-condições:**_     
* O usuário deve ter acesso à internet.     
* O membro do conselho deve estar logado.     
* Acessar "Agendar nova reunião" em "Agendar Evento".    

_**Pós-condições:**_      
* <p align=justify>O sistema deve mostrar os campos Local, Data, Horário e Observações/Tema. Esses campos devem ser preenchidos corretamente de acordo com as especificações, e então salva o registro. O sistema salva os dados da nova reunião e redireciona para a página em que se encontra os registros das outras reuniões.</p>     

_**Dados necessários:**_     
* Dados da reunião a ser salva.     

### TC03 - Editar reunião com sucesso

_**Descrição:**_     
* Esse caso de teste verifica a edição dos dados de uma reunião com sucesso.     

_**Pré-condições:**_     
* O usuário deve ter acesso à internet.     
* O membro do conselho deve estar logado.     
* Acessar a página que contém a lista de reuniões.     

_**Pós-condições:**_      
* <p align=justify> Deve-se acessar um formulário já existente e ir em Alterar formulário. Edita-se os campos desejados de acordo com as especificações e então salva o formulário. Espera-se que o sistema grave os novos dados do formulário e retorne à página que contém a lista de eventos. </p>     

_**Dados necessários:**_     
* Dados da reunião a ser editada.     


### TC04 - Excluir Reunião     

_**Descrição:**_     
* Esse caso de teste verifica a edição dos dados de uma reunião com sucesso.     

_**Pré-condições:**_     
* O usuário deve ter acesso à internet.     
* O membro do conselho deve estar logado.     
* Acessar a página que contém a lista de eventos.     
* Ter evento na lista de eventos.     

_**Pós-condições:**_      
* <p align=justify> Deve-se acessar um formulário já existente e ir em "Excluir". Espera-se que o sistema mostre uma mensagem de confirmação de exclusão. Clicar em "sim" e o sistema redireciona para a lista de eventos. A reunião excluída nesse caso de teste não deve estar presente nessa lista. </p>     

_**Dados necessários:**_     
* Nenhum.     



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

* <p align=justify>O sistema deve mostrar uma mensagem de sucesso ao enviar o arquivo. Além disso, o novo arquivo enviado deve estar disponível para visualização/edição/exclusão.</p>     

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


### TC04 - Excluir relatório        

_**Descrição:**_       

Esse caso de teste verificará a exclusão de um relatório já enviado ao sistema.       
 
_**Pŕe-condições:**_      
* O usuário deve estar conectado à internet.     
* O membro do conselho deve estar logado no sistema.    
* Ter relatórios já enviados ao sistema.     
* Acessar a opção Excluir relatório.     

_**Pós-condições:**_     

* <p align=justify>O sistema deve mostrar uma mensagem de confirmação de exclusão. A opção 'sim' deve ser selecionada, o sistema deve recarregar a página e o relatório excluído não deve estar presente na lista de relatórios.</p>     

_**Dados necessários:**_     
* Nenhum.    

