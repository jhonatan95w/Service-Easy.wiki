# Diagrama de Classe de Domínio
## **Grupo**
|Nome|TIA|
|-----|------|
|Jhonatan Zhang Deng|32138611|
|Diego Brian Park|42030528|
|Luiz Felipe Isobata Yoshiassu|41814444|
|Ian Theodoro Campanhã|42013178|

## **Dicionário de Dados**

### **Cliente**

Classe do usuário que atua como cliente do sistema .

|Atributo|Descrição|
|----------|------------
|Nome|Nome do cliente|
|CPF|CPF do cliente|
|DataDeNascimento|Data de nascimento do cliente|
|Sexo|Sexo do cliente|
|Telefone|Telefone do cliente|
|Endereço|Endereço do cliente|

### **Prestador de Serviço**

Classe do usuário que atua como cliente do sistema .

|Atributo|Descrição|
|----------|------------
|Nome|Nome do prestador de serviço|
|CPF|CPF do prestador de serviço|
|DataNascimento|Data de nascimento do prestador de serviço|
|Sexo|Sexo do prestador de serviço|
|Telefone|Telefone do prestador de serviço|
|Endereço|Endereço do prestador de serviço|
|Funções|Funções do prestador de serviço|

### **Serviço**

Classe que apresenta as informações disponíveis de um serviço realizado por um prestador de serviço.

|Atributo|Descrição|
|----------|------------
|Nome|Nome do serviço|
|Valor|Valor do serviço|

### **Pedido**

Classe que apresenta as informações do pedido feito pelo cliente.

|Atributo|Descrição|
|----------|------------
|ID|Código do pedido|
|NomeCliente|Nome do cliente que realizou o pedido|
|NomePrestadorServiço|Nome do prestador de serviço que realizará o pedido|
|Serviço|Nome do serviço que será realizado|
|Data|Data do serviço|
|Hora|Horário do serviço|
|Endereço|Endereço onde será realizado o serviço solicitado|
|Valor|Valor do pedido|
|FormaDePagamento|A forma de pagamento que será realizada o pedido |

# Diagrama de Classe de Domínio

![image](https://user-images.githubusercontent.com/84647589/202027289-fb0553a9-1012-4dca-b463-123e306c61f1.png)
