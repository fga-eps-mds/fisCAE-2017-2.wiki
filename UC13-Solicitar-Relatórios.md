## 1. Descrição:     

<p align="justify">Este caso de uso é destinado aos membros do TCU, que por meio do sistema poderá solicitar relatórios para o membro do CAE.</p>     

## 2. Atores:
* Membros do Tribunal de Contas da União..     

## 3. Pré-Condições:     

* O usuário deve ter acesso à internet;      
* O usuário deve estar logado no sistema.    

## 4. Fluxo de Eventos    

### 4.1 Fluxo Principal (FP):
<p align=justify>Este caso de uso se inicia quando o membro do TCU seleciona a opção “Solicitar Relatórios” em um dos menus apresentados;</p>   

+ <p align=justify>O membro do tribunal clica no botão “Solicitar relatórios” no menu. [FE02]</p>    
+ <p align=justify>O sistema carrega uma página com uma caixa de seleção referente ao estado e CAE que receberá a solicitação e uma caixa de texto onde é escrita a mensagem de solicitação.</p>    
+ <p align=justify>O membro do tribunal preenche e envia a solicitação. [FE01] [FE02]</p>    
+ <p align=justify>O fluxo principal do caso de uso é encerrado quando a solicitação é enviada com sucesso.</p>    

## 4.2. Fluxos Alternativos:    
Não se aplica     

## 4.3. Fluxo de Exceção:     
**[FE01]**      
<p align=justify>Caso uma ou mais campos não forem preenchidos, o sistema exibirá uma mensagem de erro indicando quais campos estão sem resposta e o membro do tribunal só poderá prosseguir com a solicitação de relatórios caso preencha o que for solicitado. </p>   
 
**[FE02]**  
<p align=justify>Caso ocorra alguma falha na conexão o sistema retornará uma mensagem de erro e recarrega a página.</p>    

## 5. Regra de Negócio:     
Campo | Formato | Obrigatoriedade | Valor          
------|------|------|------               
Estado | Caixa de seleção [strings] | sim | Todos os estados disponíveis     
------|------|------|------
Conselheiros | Caixa de seleção | sim | Todos os CAEs disponíveis.
------|------|------|------
Solicitação | String de tamanho indeterminado | sim | -

## 6. Pós-condição:     
* Não se aplica
     
