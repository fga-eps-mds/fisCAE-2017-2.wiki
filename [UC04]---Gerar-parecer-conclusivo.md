### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 24/09/2017 | 0.1 | Criação do documento. | Amanda Bezerra |
| 25/09/2017 | 0.2 | Revisão do item 4 | Amanda Bezerra |
| 26/09/2017 | 1.0 | Liberação baseline | Amanda Bezerra

## 1. Descrição
<p align="justify">Este caso de uso é destinado aos membros do Conselho, que por meio do sistema terão acesso a uma lista de questões a serem respondidas que compõem o Parecer Conclusivo.</p>

## 2. Atores
+ Membros do Conselho.

## 3. Pré-Condições

+ O usuário deve ter acesso à internet;     
+ Usuário deve estar logado no sistema.

## 4. Fluxo de Eventos     

###  4.1 Fluxo Principal:        

<p align="justify">Este caso de uso se inicia quando o membro do conselho seleciona a opção “Parecer Conclusivo” no menu principal. </p>          

1. <p align="justify"> O membro do conselho clica no botão Parecer Conclusivo no menu</p>    
2. <p align="justify">O membro do conselho clica no botão “Gerar parecer conclusivo”;</p>      
3. <p align="justify">O membro verá na tela um formulário de questões a ser preenchido;</p>       
4. <p align="justify">Após selecionar todas as respostas contidas no formulário o membro do conselho deve clicar no botão "Continuar";            
5. <p align="justify">O membro do conselho deve preencher o campo “Membros do conselho que estão presentes:”;</p>
6. <p align="justify">O membro do conselho clica na opção “Submeter Parecer Conclusivo”;</p>
7. <p align="justify">Aparece na tela a mensagem “Confirmar e enviar Parecer Conclusivo?” e ao clicar no botão “Sim“, o caso de uso é encerrado.</p>

## 4.2. Fluxos Alternativos
<p align="justify">Não se aplica.</p>

## 4.3. Fluxo de Exceção:
1. <p align="justify">No passo 4 do fluxo principal, caso uma ou mais questões não forem preenchidas o sistema exibirá uma mensagem de erro indicando quais questões estão sem resposta e o membro do conselho só poderá prosseguir o fluxo principal caso preencha o que for solicitado.</p>       
2. <p align="justify">No passo 7 do fluxo principal, caso o membro do conselho selecione a opção “Não”, o sistema exibirá uma mensagem ressaltando a importância do envio do Parecer Conclusivo, salvará o que for preenchido, mas indicará ao membro do conselho que o parecer não foi concluído e a tarefa está pendente, encerrando o caso de uso.</p>   

# 5. Regra de Negócio    
Campo | Formato | Obrigatoriedade | Valor          
------|------|------|------               
Campo de texto | String de até 500 caracteres | sim | -              
Checkbox | Check | Sim | -
