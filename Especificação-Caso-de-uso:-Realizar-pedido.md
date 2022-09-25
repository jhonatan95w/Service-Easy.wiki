Aluno: Ian Theodoro Campanhã - 42013178


## Caso de realização de pedido

* Atores: Cliente, Prestado de Serviços, Sistema
* Nome: Realizar Pedido
* Sumário: Permitir que o Cliente agende um serviço na Plataforma
* Complexidade: Baixa
* Pré-Condições: Cadastro do Cliente na Plataforma
* Pós-Condições: Informações sobre o pedido são enviadas por e-mail ao Consumidor
* Ponto de inclusão: Nenhum
* Ponto de extensão: Nenhum

## Fluxo Principal

1. Cliente Seleciona Prestador de serviço 
2. Sistema exibe Data(s) e Horário(s) disponíveis
3. Cliente Seleciona data e hora e solicita o serviço
4. Sistema envia solicitação para o Prestador de serviço
5. Prestador de serviço aceita a solicitação
6. Sistema notifica Cliente
7. Pedido realizado

## Fluxo alternativo - Prestador de serviço recusa solicitação

5. Prestador de serviço recusa solicitação
6. Sistema notifica Cliente
7. Retorna para passo 1: Cliente Seleciona Prestador de serviço

 