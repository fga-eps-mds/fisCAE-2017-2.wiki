### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 24/09/2017 | 0.1 | Criação do documento. | Mônica Galvão |
| 27/09/2017 | 1.0 | Liberação baseline | Mônica Galvão |

## 1. Descrição:     

Este caso de uso é destinado ao membro do conselho, que por meio do sistema agendará as inspeções escolares dos   CAEs.     

## 2. Atores:     
* Membros do Conselho.     

## 3. Pré-Condições:     
* O usuário deve ter acesso à internet;     
* Usuário deve estar logado no sistema;     

## 4. Fluxo de Eventos     

### 4.1 Fluxo Principal (FP):     
* Este caso de uso se inicia quando o membro do conselho seleciona a opção “Agendar Visita”.     

_**1)**_ O membro do conselho, advindo do comando agendar evento do caso de uso UC05 clica no botão Agendar Visita.      

_**2)**_ As visitas anteriormente agendadas estão listadas nesta página.     

_**3)**_ Ao clicar no botão “Agendar nova visita”, o membro do conselho será encaminhado para um formulário para preencher os dados da visita.     

_**4)**_ O formulário terá que ser preenchido com o nome da escola a ser inspecionada por meio de pesquisa, a data e horário da visita e o nome dos membros que farão a visita.       

_**5)**_ Após preencher todos os dados o membro clicará no botão “Ok” para agendar novo “Evento/Visita”.     

_**6)**_ O membro é novamente encaminhado para a tela que lista as visistas agendadas.      

_**7)**_ Ao clicar em uma das visitas já agendadas ele abre o formulário novamente para caso queira fazer alguma alteração ou observação. Nessa tela o usuário terá a opção de dar “ok” e voltar para a tela anterior, ou a opção “excluir”.      

_**8)**_ No passo 7 caso o usuário opte por excluir o evento, aparecerá um pop-up de confirmação de exclusão, e o evento será excluído permanentemente ou não dependendo da resposta do usuário.      

_**9)**_ Em ambos os casos, independente da opção clicada pelo usuário ele será direcionado para a tela onde são listados os eventos.      

_**10)**_ O FP se encerra quando o usuário clica na opção voltar.      

### 4.2. Fluxos Alternativos     

_**1 -**_ Haverá um botão “Visualizar visitas já realizadas” com as informações das visitas que já foram realizadas para consulta em uma lista ordenada pela data do mais antigo ao mais recente.     

_**2 -**_ Eventos que forem acontecendo sairão da agenda e serão encaminhados para a lista de eventos já realizados.     

_**3 -**_ Os dados dessa lista estão disponíveis apenas para consulta.      

_**4 -**_ O FA termina quando o usuário clica no botão voltar.      

### 4.3. Fluxo de Exceção:     
   <p align=justify>Se não houver nenhuma visita previamente agendada, no passo 2, a lista com as visitas estará vazia, e a mensagem “Nenhuma visita agendada aparecerá na tela”.</p>
    <p align=justify>O usuário só conseguirá agendar uma visita se preencher todos os campos do formulário do passo 4 com entradas válidas. Caso contrário o sistema gerará um erro de exceção e uma mensagem alertando os campos a serem revisados aparecerá na tela.</p> 
     <p align=justify>O usuário que for editar um dos eventos previamente agendados deve se atentar ao preenchimento dos dados com entradas válidas, caso contrário o sistema gerará um erro de exceção e uma mensagem alertando os campos a serem revisados aparecerá na tela.</p> 
Eventos excluídos não poderão ser recuperados.      

## 5. Regra de Negócio:     

| Campo | Formato | Obrigatoriedade | Valor |
|:-------------------------------------------------:|:-----------------------------:|:---------------:|:----------:|
| Nome da Escola | String de até 30 caracteres | Sim |  |
| Data | Data type | Sim | dd/mm/yyyy |
| Horário | Time | Sim | hh:mm |
| Nomes dos membros do CAE responsáveis pela visita | String de até 1000 caracteres | Sim |  |

 
## 6. Pós-condição:     
* Não se aplica
