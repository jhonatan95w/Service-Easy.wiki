Com as fronteiras e atividades do negócio desenvolvidas, montamos o seguinte diagrama de casos de uso:

![image](https://user-images.githubusercontent.com/84647589/190935154-6198fb10-b27e-4aa7-bdaa-f30be120a2e3.png)

## Dicionário de Dados

|  Ator  |Descrição|
|------- |----------|
|Cliente |Usuário que necessita de um prestador de serviço.|
|Prestador de serviço|Usuário que  divulga seus serviços no aplicativo.|
|Funcionário|Responsável por validar os dados dos usuários|

|  Casos de Uso  |Descrição|
|------- |----------|
|Realizar cadastro|O usuário cadastra-se no aplicativo informando seus dados relevantes. No caso do prestador de serviço,os dados serão validados|
|Validar cadastro|O funcionário verifica se o prestador de serviço possui qualificação no tipo de serviço que deseja prestar|
|Anunciar serviço |O prestador de serviço publica no aplicativo, o seu serviço com os horários e datas de acordo com sua disponibilidade|
|Pesquisar por prestadores de serviço|O cliente busca por prestadores de serviço com parâmetros de filtragem (nome, localização, especialidade, disponibilidade) e recebe a lista de prestadores de serviço de acordo com as informações passadas.|
|Realizar pedido|O cliente escolhe entre os dias e horários disponíveis, a solicitação é enviada para o prestador de serviço e com isso, ele confirma ou recusa e caso seja confirmado será cobrado uma taxa de serviço no valor final sendo pago pelo cliente|
|Visualizar histórico de pedidos|O cliente poderá visualizar os seus pedidos, com isso poderá cancelar o pedido caso não queira mais o serviço |
