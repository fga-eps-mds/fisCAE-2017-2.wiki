### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 24/09/2017 | 0.1 | Criação do documento. | Luis Bruno, Mateus Sousa |
| 27/09/2017 | 1.0 | Liberação baseline | Luis Bruno, Mateus Sousa |



## 1. Descrição:     

<p align="justify">Este caso de uso é destinado ao membro do conselho, onde ele pode visualizar, excluir e fazer download e upload de relatórios.</p>     

## 2. Atores:
* Membros do Conselho.     

## 3. Pré-Condições:     

* O usuário deve ter acesso à internet;      
* O usuário deve estar logado no sistema.    

## 4. Fluxo de Eventos    

### 4.1 Fluxo Principal (FP):
* <p align=justify>Este caso de uso se inicia quando o membro do conselho seleciona a opção “Relatórios”</p>
<p align=justify>4.1.1 O membro do conselho seleciona uma das opções disponíveis a ele, tais como: visualizar relatórios, alterar relatório ou remover relatório;</p>    

### _**i)**_ Caso seja selecionado visualizar relatório [FE01]:    
* Uma nova página é carregada apresentando os relatórios no sistema;     
* O membro do conselho seleciona um dos relatórios disponíveis;     
* Uma nova página é aberta com o relatório selecionado no passo anterior no formato pdf;     
* O fluxo principal do caso de uso é encerrado.     

### _**ii)**_ Caso seja selecionado alterar relatório [FE01]:    
* Uma nova página é carregada apresentando os relatórios no sistema;     
* O membro do conselho seleciona um dos relatórios disponíveis;    
* Uma janela é aberta para seleção de um novo relatório em formato  pdf; [FE02]    
* O membro do conselho seleciona um novo relatório;    
* O relatório é enviado ao sistema;    
* O sistema retorna uma mensagem de confirmação de envio;    
* O fluxo principal do caso de uso é encerrado.    

### _**iii)**_ Caso seja selecionado inserir relatório [FE01]:    
* Uma janela é aberta para seleção de um novo relatório em formato  pdf; [FE02]    
* O membro do conselho seleciona um novo relatório;    
* O relatório é enviado ao sistema;    
* O sistema retorna uma mensagem de confirmação de envio;    
* O fluxo principal do caso de uso é encerrado.    

### _**iv)**_ Caso seja selecionado excluir relatório [FE01]:    
* Uma nova página é carregada apresentando os relatórios no sistema;    
* O membro do conselho seleciona um dos relatórios disponíveis;    
* O sistema mostra uma mensagem de confirmação de exclusão;    
* O fluxo principal do caso de uso é encerrado.    

## 4.2. Fluxos Alternativos:    
Não se aplica     

## 4.3. Fluxo de Exceção:     
**[FE01]**      
* Caso ocorra alguma falha na conexão, o sistema retornará uma mensagem de erro;      
* O sistema recarrega a página.     
 
**[FE02]**      
* O usuário seleciona um arquivo no formato diferente do suportado;     
* O sistema envia uma mensagem de erro;     
* O sistema recarrega a janela para seleção do arquivo.     

## 5. Regra de Negócio:     
* Não se aplica.     

## 6. Pós-condição:     
* Após finalizar o caso de uso, o sistema recarrega a página do menu de opções.     
