# 🔌 APIs e Integrações
Esta seção documenta os endpoints disponíveis na arquitetura de microservices do projeto Saborize.

Nota Importante: Todas as requisições devem ser feitas através do API Gateway (Porta 8765). Não chame os microserviços diretamente.

# 🔐 Autenticação
A API utiliza JWT (JSON Web Token) para proteger rotas sensíveis (iniciadas por /ws/). Para acessar essas rotas, é necessário enviar o cabeçalho Authorization com o prefixo Bearer.

### Formato do Header:

HTTP

Authorization: Bearer <_token_>


# 📚 Lista de Endpoints e Exemplos
Abaixo estão os principais fluxos de uso da aplicação.

## 1. Autenticação e Cadastro (auth-service)

### Cadastrar Usuário

_**URL: POST /auth/signup**_




**Descrição**: Cria um novo usuário (Cliente padrão).

cURL:

curl -X POST http://localhost:8765/auth/signup \
-H "Content-Type: application/json" \
-d '{
    "name": "Cliente Saborize",
    "email": "cliente@email.com",
    "password": "senha123"
}'

***


### **Login (Obter Token)**

_**URL: POST /auth/signin**_

**Descrição**: Autentica o usuário e retorna o Token JWT necessário para as outras requisições.

cURL:

curl -X POST http://localhost:8765/auth/signin \
-H "Content-Type: application/json" \
-d '{
    "email": "cliente@email.com",
    "password": "senha123"
}'

## 2. Perfil e Preferências (auth-service)

### Atualizar Preferências

_**URL: PUT /ws/users/me/preferences**_

Autenticação: Necessária.

**Descrição**: Atualiza as configurações do app (Tema, Notificações e Moeda Preferida).

cURL:

curl -X PUT http://localhost:8765/ws/users/me/preferences \
-H "Authorization: Bearer SEU_TOKEN_AQUI" \
-H "Content-Type: application/json" \
-d '{
    "notificationsEnabled": true,
    "darkModeEnabled": true,
    "fontSize": "SMALL",
    "preferredCurrency": "USD"
}'

## 3. Planos e Produtos (product-service)

### **Listar Planos (Público)**

_**URL: GET /products/{moeda}**_

Autenticação: Não necessária.

**Descrição**: Retorna todos os planos. O parâmetro {moeda} (ex: BRL, USD) converte o preço automaticamente usando a API do Banco Central.

cURL:

### Exemplo listando planos com preços convertidos para Dólar
curl -X GET http://localhost:8765/products/USD

***

### **Criar Plano (Admin)**

_**URL: POST /ws/products**_

Autenticação: Necessária (Requer usuário Admin).

**Descrição**: Cria um novo plano de assinatura.

cURL:

curl -X POST http://localhost:8765/ws/products \
-H "Authorization: Bearer TOKEN_ADMIN" \
-H "Content-Type: application/json" \
-d '{
    "name": "Plano Fast Food",
    "description": "3 cupons de 25% de desconto todo mês.",
    "currency": "BRL",
    "price": 30.00,
    "imageUrl": "http://img.com/burger.png"
}'

## 4. Gestão de Restaurantes (product-service)

### Criar Restaurante (Admin)

URL: POST /ws/restaurants

Autenticação: Necessária (Admin).

**Descrição**: Cadastra um estabelecimento parceiro.

cURL:

curl -X POST http://localhost:8765/ws/restaurants \
-H "Authorization: Bearer TOKEN_ADMIN" \
-H "Content-Type: application/json" \
-d '{ "name": "Pastel da Esquina" }'

***

### Associar Restaurante a um Plano (Admin)

_**URL: POST /ws/products/{idPlano}/restaurants/{idRestaurante}**_

Autenticação: Necessária (Admin).

**Descrição**: Define que um plano é aceito em determinado restaurante.

cURL:

**Associa o Restaurante ID 15 ao Plano ID 1**

curl -X POST http://localhost:8765/ws/products/1/restaurants/15 \
-H "Authorization: Bearer TOKEN_ADMIN"

***

### Remover Restaurante de um Plano (Admin)

_**URL: DELETE /ws/products/{idPlano}/restaurants/{idRestaurante}**_

**Descrição**: Remove a associação.

## 5. Assinaturas e Pedidos (order-service)

### Realizar Assinatura (Checkout)

_**URL: POST /ws/orders**_

Autenticação: Necessária.

**Descrição**: O usuário compra um plano. O backend registra o preço histórico da compra.

cURL:

curl -X POST http://localhost:8765/ws/orders \
-H "Authorization: Bearer SEU_TOKEN_AQUI" \
-H "Content-Type: application/json" \
-d '{
    "items": [
        { "productId": 1, "quantity": 1 }
    ]
}'

***

### Minhas Assinaturas

_**URL: GET /ws/orders/{moeda}**_

Autenticação: Necessária.

**Descrição**: Lista todas as assinaturas do usuário logado, convertendo o valor histórico para a moeda desejada.