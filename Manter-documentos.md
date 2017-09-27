## 1. Descrição
<p align="justify">Este caso de uso é destinado aos membros do conselho, que por meio do sistema manterá disponível para acesso os documentos produzidos.</p>
       
## 2. Atores
+ Membros do Conselho.

## 3. Pré-Condições

+ O usuário deve ter acesso à internet;     
+ Usuário deve estar logado no sistema.

## 4. Fluxo de Eventos  
### 4.1 Fluxo Principal (FP):     
                
****4.1.1 - Plano de ação     
               
<p align="justify">Essa funcionalidade se inicia quando o membro do conselho seleciona a opção “Plano de ação” em um dos menus apresentados.</p>          
<p align="justify">O membro do conselho seleciona uma das opções disponíveis a ele, tais como: visualizar plano de ação, alterar plano de ação ou remover plano de ação.</p>         
   
### i. Caso seja selecionado visualizar plano de ação:
+ <p align="justify"> Uma nova página é carregada apresentando os planos de ações cadastrados no sistema;</p>    
+ <p align="justify">O membro do conselho seleciona um dos planos disponíveis;</p>      
+ <p align="justify">Uma nova página é aberta com o plano de ação selecionado no passo anterior no formato pdf;</p>       
+ <p align="justify">Ao membro do conselho fica disponível a opção de voltar para páginas anteriores, podendo escolher, caso queira, outro plano de ação para consulta;            
+ <p align="justify">O fluxo principal dessa funcionalidade se encerra quando o membro volta ao menu;      
### ii. Caso seja selecionado alterar plano de ação
+ <p align="justify">Uma nova página é carregada ficando disponível ao membro do conselho enviar um novo arquivo em formato pdf;</p>
+ <p align="justify">Após o envio, é possível voltar para páginas anteriores ou voltar ao menu;</p>
### iii. Caso seja selecionado inserir novo plano
+ <p align="justify">Uma nova página é aberta com a opção de envio de novo arquivo pdf;</p>
+ <p align="justify">Após o envio, a página anterior é carregada novamente;</p>
### iv. Caso seja selecionado excluir plano de ação
+ <p align="justify">Opções de exclusão de arquivo passam a ficar disponíveis;</p>
+ <p align="justify">Ao clicar em excluir este arquivo, o mesmo é deletado e a página é recarregada;</p>
# 5. Regra de Negócio    
Campo | Formato | Obrigatoriedade | Valor          
------|------|------|------               
 arquivo | fileField | sim | -               
