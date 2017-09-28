<h1>UC01 - Realizar denúncia</h1> 

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 27/09/2017 | 1.0 | Liberação de baseline | José Aquiles e Miguel Santos |

<h2>1. Descrição:</h2>

Criação e manutenção das funcionalidades de login, registro e manutenção de usuário.
<h2>2. Atores:</h2>

Membros do Conselho.

<h2>3. Pré-Condições:</h2>

O usuário deve ter acesso à internet;     
Usuário deve estar logado no sistema;

<h2>4. Fluxo de Eventos</h2>

<h3>4.1 Fluxo Principal (FP):</h3>

Este caso de uso se inicia quando o membro do conselho seleciona a opção “registrar ou login”
<h3>4.2. Fluxos Alternativos</h3>

Recuperação de senha.     
Recuperação de nome de usuário.

<h3>4.3. Fluxo de Exceção:</h3>

No caso de erro no registro, o usuário será levado a utilizar outros dados, ou atribuir dados não indexados.
No caso de erros no login o sistema retornará uma mensagem de erro ao usuário, e irá pedir uma nova tentativa.


<h2>5. Regra de Negócio:</h2>


**Campo** | **Formato** | **Obrigatoriedade** | **valor**
 ----------|-------|------------- |------------
| Email|string@strng |sim | string
|Nome |string |sim | -
|Endereço |estado 2 char |sim | string
|| municipio string |sim | -
|| bairro string |sim | -
|| complemento string |não | -
|| cep 8 int |sim | int
|cpf|11 int |sim | int
|telefone|10 a 11 int |não | int
|senha|int ou string ***** |sim | string
|nome de usuario|string |sim | string