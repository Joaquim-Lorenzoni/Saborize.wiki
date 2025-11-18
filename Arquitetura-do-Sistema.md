**Diagrama de Arquitetura:** Um diagrama que descreve a
estrutura geral do sistema, mostrando componentes
principais, como banco de dados, backend, frontend, e
APIs.
**Componentes do Sistema:** Detalhes sobre cada
componente, seu papel e como eles se comunicam entre
si.
**Tecnologias Utilizadas:** Quais tecnologias, linguagens de
programação e frameworks foram usados no
desenvolvimento.
**Exemplo:** este capítulo pode incluir um diagrama de
arquitetura que mostra a separação entre o frontend,
backend, e os serviços de banco de dados, além de
detalhes sobre o uso do Node.js no backend e React.js no
frontend.

# 🏗️ Arquitetura do Sistema
O sistema Saborize foi desenvolvido utilizando uma arquitetura baseada em Microservices, garantindo escalabilidade, desacoplamento e facilidade de manutenção. A comunicação entre os serviços é majoritariamente síncrona via REST (OpenFeign), centralizada por um API Gateway.

# 📊 Diagrama de Arquitetura
Abaixo, o diagrama ilustra o fluxo de comunicação entre o Front-end, o Gateway e os Microserviços internos, bem como a integração com APIs externas e Bancos de Dados.

## Snippet de código

    %% Atores Externos
    User((Usuário/Admin))
    Mobile[App Mobile React Native]
    BancoCentral[API Banco Central]

    %% Camada de Infraestrutura
    subgraph Infraestrutura
        Gateway[API Gateway <br/> (Porta 8765)]
        Eureka[Service Discovery <br/> (Eureka)]
        Config[Config Server]
    end

    %% Microserviços de Negócio
    subgraph Backend Microservices
        Auth[Auth Service <br/> (Gestão de Usuários)]
        Product[Product Service <br/> (Planos & Restaurantes)]
        Order[Order Service <br/> (Assinaturas)]
        Currency[Currency Service <br/> (Cotação Moedas)]
    end

    %% Camada de Dados
    subgraph Banco de Dados
        DB_Auth[(PostgreSQL <br/> db_auth)]
        DB_Product[(PostgreSQL <br/> db_product)]
        DB_Order[(PostgreSQL <br/> db_order)]
    end

    %% Fluxos
    User -->|Interage| Mobile
    Mobile -->|HTTPS/REST| Gateway
    
    Gateway -->|Valida Token & Roteia| Auth
    Gateway -->|Roteia| Product
    Gateway -->|Roteia| Order
    Gateway -->|Roteia| Currency

    %% Comunicação entre Serviços
    Product -.->|Feign Client| Currency
    Order -.->|Feign Client| Product
    Order -.->|Feign Client| Currency

    %% Persistência
    Auth --> DB_Auth
    Product --> DB_Product
    Order --> DB_Order

    %% Integrações Externas
    Currency -->|Consulta| BancoCentral

    %% Infraestrutura
    Auth -.->|Registra| Eureka
    Product -.->|Registra| Eureka
    Order -.->|Registra| Eureka
    Currency -.->|Registra| Eureka
    Gateway -.->|Busca Rotas| Eureka

# 🧩 Componentes do Sistema
O backend é composto pelos seguintes serviços independentes:

## 1. API Gateway (gateway-service)
Função: Atua como a única porta de entrada para o sistema.

### Responsabilidades:

Roteamento inteligente de requisições para os microserviços corretos.

Segurança: Filtro global (AuthFilter) que intercepta requisições, valida o Token JWT e injeta o contexto do usuário (ID, Email) nos headers antes de encaminhar para os serviços internos.

## 2. Service Discovery (discovery-service)
Tecnologia: Netflix Eureka Server.

Função: Mantém um registro dinâmico de todas as instâncias de microserviços ativas, permitindo que o Gateway e outros serviços encontrem uns aos outros sem hardcode de URLs.

## 3. Config Service (config-service)
Função: Centraliza as configurações (application.properties) de todos os microserviços, permitindo alterações de configuração sem necessidade de recompilar o código.

## 4. Auth Service (auth-service)
Função: Gerenciamento de identidade e acesso.

### Responsabilidades:

Cadastro e Login de usuários (Clientes e Admins).

Geração e assinatura de tokens JWT.

Gestão de perfil e preferências do usuário (ex: moeda favorita, tema).

## 5. Product Service (product-service)
Função: Catálogo de planos de assinatura e estabelecimentos.

### Responsabilidades:

CRUD de Planos ("Produtos") e Restaurantes parceiros.

Associação lógica entre Planos e Restaurantes (relação Many-to-Many).

Integração com o currency-service para exibir preços convertidos conforme a preferência do usuário.

## 6. Order Service (order-service)
Função: Gestão de vendas e assinaturas.

### Responsabilidades:

Processamento de checkout ("Assinar um plano").

Histórico de assinaturas do usuário ("Meus Cupons").

Armazenamento do preço histórico no momento da compra.

## 7. Currency Service (currency-service)
Função: Utilitário de conversão monetária.

### Responsabilidades:

Consumo da API externa do Banco Central do Brasil (BCB) para obter cotações em tempo real.

Implementação de Cache e Fallback (Resilience4j) para garantir alta disponibilidade mesmo se a API externa falhar.

# 🛠️ Tecnologias Utilizadas
A stack tecnológica foi escolhida visando robustez, escalabilidade e conformidade com padrões de mercado.

## Backend & Middleware:

Linguagem: Java 21

Framework Principal: Spring Boot 3.x

Arquitetura de Nuvem: Spring Cloud (Gateway, Netflix Eureka, Config, OpenFeign)

Segurança: Spring Security, JWT (JSON Web Token)

Resiliência: Resilience4j (Circuit Breaker)

Cache: Caffeine Cache

## Banco de Dados:

**SGBD**: PostgreSQL

**Versionamento de Banco**: Flyway Migration

**ORM**: Hibernate / Spring Data JPA

## Frontend:

Framework: React Native (Expo)

Linguagem: JavaScript/TypeScript

## Ferramentas de Desenvolvimento:

IDE: Eclipse / VS Code

Build: Maven

Testes de API: Postman

Versionamento: Git / GitHub