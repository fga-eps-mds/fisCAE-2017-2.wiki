### Histórico de Versão

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 14/09/2017 | 0.1 | Criação do documento. | Amanda Bezerra, Mônica Galvão e Eduardo Junio |
| 16/09/2017 | 0.2 | Revisão dos item 4 e 5| Amanda Bezerra, Mônica Galvão e Eduardo Junio |
| 26/09/2017 | 1.0 | Liberação baseline | Amanda Bezerra, Mônica Galvão e Eduardo Junio |

## 1. Descrição
<p align="justify">Este caso de uso é destinado ao membro do conselho, que por meio dele terá acesso ao check list com a finalidade de gerar relatórios.</p>

## 2. Atores
+ Membros do Conselho.

## 3. Pré-Condições

+ Usuário deve estar logado no sistema.

## 4. Fluxo de Eventos

###  4.1 Fluxo Principal:

<p align="justify">Este caso de uso se inicia quando o membro do conselho seleciona a opção “ Iniciar Visita”.</p>

1. <p align="justify"> O membro do conselho clica no botão “Iniciar Visita” no menu.</p>
2. <p align="justify">Na tela ele será orientado a selecionar a escola em que a visita será realizada  por meio de uma pesquisa.</p>
3. <p align="justify">O usuário verá na tela os formulários a serem preenchidos, e poderá escolher por qual começar. Independente da opção selecionada o fluxo seguinte segue o mesmo padrão.</p>
4. <p align="justify">O sistema carrega uma nova página com o fluxo de perguntas do cheklist  seguindo o padrão “One Thing per Page” que  mantém o foco do usuário trazendo para a tela uma pergunta por vez.</p>
5. <p align="justify">O usuário submete o formulário preenchido,  e volta para a tela de seleção de formulários onde ele tem que selecionar novo formulário a ser preenchido e sendo assim terá acesso ao item 4 novamente.</p>
6. <p align="justify">Ao fim do preenchimento de todos os formulários o usuário tem a “opção submeter relatório” clicável e é direcionado a clicá-la para submeter o mesmo.</p>
7. <p align="justify">O usuário é levado para a página de confirmação da submissão do relatório, e aparece a opção “voltar para a página inicial” na tela, encerrando assim o caso de uso.</p>

## 4.2. Fluxos Alternativos
<p align="justify">Não se aplica.</p>

## 4.3. Fluxo de Exceção:
1. <p align="justify">No passo 2 do FP, caso o usuário pesquise uma escola que não existe em seu município, o sistema lançará uma exceção e retornará uma mensagem de erro.</p>
2. <p align="justify">No passo 4, o usuário terá que preencher o formulário, ítem por ítem, caso seja submetido um item sem valor, o sistema lançará uma exceção e retornará uma mensagem de erro avisando que o item não pode ser submetido em branco nem com um tipo de dado diferente do solicitado.</p>
3. <p align="justify">No passo 5, o usuário não poderá submeter o relatório sem antes preencher todos os formulários disponíveis, caso ele tente clicar para submeter o relatório, o sistema lançará uma exceção e retornará uma mensagem de erro alertando a necessidade de se preencher todos os formulários. </p>

# 5. Regra de Negócio
Campo | Formato | Obrigatoriedade | Valor
------|------|------|-----
Campo de texto | String de até 200 caracteres | Sim | -
Data | String de  10 caracteres | Sim | (dd/mm/yyyy)
Checkbox | Check | Sim | sim, não ou não se aplica
Observações | String até 1000 caracteres | Não | -
