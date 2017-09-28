### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 24/09/2017 | 0.1 | Criação do documento. | Eduardo Júnio |
| 27/09/2017 | 1.0 | Liberação baseline | Eduardo Júnio |

## 1. Descrição     
<p align=justify>Este caso de uso é destinado aos membros do conselho, que por meio do sistema manterá atualizado as informações referente às atividades do ano seguinte.</p>     

## 2. Atores     
* Membros do Conselho.     

## 3. Pré-Condições     
* O usuário deve ter acesso à internet;     
* Usuário deve estar logado no sistema;     

## 4. Fluxo de Eventos     

### 4.1 Fluxo Principal (FP):     

* Este caso de uso se inicia quando o membro do conselho seleciona a opção “Plano de Ação” em um dos menus apresentados;     

<p align=justify>O membro do conselho seleciona uma das opções disponíveis a ele, tais como: visualizar plano de ação, alterar plano de ação ou remover plano de ação;</p>    

_**a.**_ Caso seja selecionado visualizar plano de ação:        

  _i._ Uma nova página é carregada apresentando os planos de ações cadastrados no sistema;     

  _ii._ O membro do conselho seleciona um dos planos disponíveis;     

  _iii._ Uma nova página é aberta com o plano de ação selecionado no passo anterior no formato pdf;     

  _iv._ Ao membro do conselho fica disponível a opção de voltar para páginas anteriores, podendo escolher, caso queira, outro plano de ação para consulta;	     

  _v._ O fluxo principal do caso de uso se encerra quando o membro volta ao menu;     

_**b.**_ Caso seja selecionado alterar plano de ação:     

  _i._ Uma nova página é carregada ficando disponível ao membro do conselho enviar um novo arquivo em formato pdf;     

  _ii._ Após o envio, é possível voltar para páginas anteriores ou voltar ao menu;     

_**c.**_ Caso seja selecionado inserir novo plano:      

  _i._ Uma nova página é aberta com a opção de envio de novo arquivo pdf;     

  _ii._ Após o envio, a página anterior é carregada novamente;     

_**c.**_ Caso seja selecionado excluir plano de ação:     

  _i._ Opções de exclusão de arquivo passam a ficar disponíveis;     

  _ii._ Ao clicar em excluir este arquivo, o mesmo é deletado e a página é recarregada;     


### 4.2. Fluxos Alternativos      

<p align=justify>Há  na barra de menu , opções referentes a outras funcionalidades do sistema, sendo permitido ao membro do conselho optar em “desviar” o fluxo principal da funcionalidade para realizar outras atividades dentro do programa.</p>
 

### 4.3. Fluxo de Exceção:     

<p align=justify> Em caso de exceções, blocos “try” e “catch” implementados nas funções que controlam as funcionalidades do sistema são capazes de dar o correto tratamento desses eventos, não permitindo que esses cheguem ao usuário. O tratamento é feito como descrito logo em seguida.</p>     

<p align=justify>Caso não haja plano de ação disponível no sistema, o software  apresenta ao usuário a informação de que não há registros de plano de ação disponíveis, permitindo aos membros do conselho retornar às  páginas anteriores ou selecionar no menu de navegação outra opções disponíveis a ele. A mesma coisa ocorre caso não seja possível alterar, carregar novo arquivo ou excluir, sendo que para esses casos, é retornado uma mensagem ao usuário informando que a ação não pôde ser realizada.</p>     

## 5. Regra de Negócio     

| Campo | Formato | Obrigatoriedade | Valor |
|:-------:|:----------:|:---------------:|:-----:|
| Arquivo | File field | Sim |  |

## 6. Pós-condição     
* Não se aplica     
