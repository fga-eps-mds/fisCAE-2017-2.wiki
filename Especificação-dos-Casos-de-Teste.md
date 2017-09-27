**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
20/09/2017 | 1.0      | Estrutura inicial  | Marcelo 
22/09/2017 | 1.1      | Checklist  | Henrique, Ramon, Eduardo, Amanda e Mônica
22/09/2017 | 1.2      | Acessar Documentos  | Henrique, Matheus C, Matheus C, Luis Bruno
22/09/2017 | 1.3      | Usuário  | Henrique, Hugo, José, Miguel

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

## TC01

## TC02

# UC15 Acessar Documentos

## TC01

## TC02
