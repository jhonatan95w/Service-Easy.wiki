Aluno: Luiz Felipe Isobata Yoshiassu - 41814444
# Casos De Realização do Cadastro
### * Atores: Cliente, Prestador de Serviço, Funcionário
### * Nome: Realizar Cadastro
### * Complexidade: Baixa
### * Sumário: Permitir que o Cliente ou o Prestador de Serviço façam o cadastro
### * Pré-Condições: Nenhum
### * Pós-Condições: Informações sobre o cadastro são armazenadas na plataforma
### * Ponto de inclusão: Nenhum
### * Ponto de extensão: Prestadores de Serviço que estiverem fazendo cadastro terão seus cadastros validados pelo Funcionário

# Fluxo Principal
## * Cadastro de Cliente: 
### 1. Cliente clica em "Cadastrar - Cliente"
### 2. Sistema mostra Janela de Cadastro de Cliente
### 3. Cliente informa dados
### 4. Cliente clica em "Confirmar"
### 5. Sistema confere os dados
### 6. Sistema registra os dados

## * Cadastro de Prestador de Serviço:
### 1. Prestador de Serviço clica em "Cadastrar - Prestador de Serviço"
### 2. Sistema mostra Janela de Cadastro do Prestador de Serviço
### 3. Prestador de Serviço informa dados
### 4. Prestador de Serviço clica em "Confirmar"
### 5. Sistema envia os dados do Prestador de Serviço para o Funcionário
### 6. Funcionário valida os dados do Prestador
### 7. Sistema registra os dados validados

# Fluxo alternativo - Cadastro do Prestador de Serviço é recusado pelo Funcionário
### 6. Funcionário recusa os dados do Prestador
### 7. Sistema notifica Prestador de Serviço
### 8. Retorna para o passo 2:  Sistema mostra Janela de Cadastro do Prestador de Serviço
