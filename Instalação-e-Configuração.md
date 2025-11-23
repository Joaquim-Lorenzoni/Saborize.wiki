# Instalação, Configuração e Execução do Sistema
Este documento descreve todos os pré-requisitos, passos de instalação e configurações necessárias para e---
## 1 Pré-requisitos
Antes de iniciar a instalação, certifique-se de que o ambiente possui os seguintes softwares, ferramenta### ■ Ferramentas Gerais
- **Git** (para clonar os repositórios)
- **Java 21 (JDK 21)**
- **Node.js 18+**
- **NPM ou Yarn**
- **Docker + Docker Compose** (opcional, mas recomendado)
- **PostgreSQL 14+**
---
## 2 Pré-requisitos do Back-end
### Tecnologias utilizadas
O back-end é composto por múltiplos microsserviços independentes:
- **Java 21**
- **Spring Boot**
- **Spring Cloud Gateway**
- **Netflix Eureka**
- **Spring Cloud Config**
- **OpenFeign**
- **Resilience4j**
- **Caffeine Cache**
- **PostgreSQL**
- **Flyway Migration**
### Bancos necessários
Crie três bancos:
- `db_auth`
- `db_product`
- `db_order`
---
## 3 Pré-requisitos do Front-end
O front-end foi desenvolvido com **React (.jsx)** e exige:
- Node.js 18+
- NPM ou Yarn
---
# 4 Passo a Passo de Instalação
## 4.1. Configuração do Back-end
### 1. Clone os repositórios
```bash
git clone https://seu-repo/gateway-service.git
git clone https://seu-repo/discovery-service.git
git clone https://seu-repo/config-service.git
git clone https://seu-repo/auth-service.git
git clone https://seu-repo/product-service.git
git clone https://seu-repo/order-service.git
git clone https://seu-repo/currency-service.git
```
### 2. Configure variáveis de ambiente
```bash
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=senha
JWT_SECRET=chave_super_secreta
CONFIG_REPO_URI=https://seu-git/config-repository.git
```
---
## 4.2. Inicializando a infraestrutura
### 1 Service Discovery (Eureka)
```bash
cd discovery-service
./mvnw spring-boot:run
```
### 2 Config-Service
```bash
cd config-service
./mvnw spring-boot:run
```
Arquivos de configuração necessários:
```
application.yml
auth-service.yml
product-service.yml
order-service.yml
gateway-service.yml
currency-service.yml
```
### 3 Microsserviços
```bash
cd auth-service
./mvnw spring-boot:run
cd product-service
./mvnw spring-boot:run
cd currency-service
./mvnw spring-boot:run
cd order-service
./mvnw spring-boot:run
```
### 4 API Gateway
```bash
cd gateway-service
./mvnw spring-boot:run
```
Rotas:
```
/auth/**
/products/**
/orders/**
```
---
##  4.3. Docker (opcional)
```bash
docker compose up -d
```
---
# 5 Front-end
### 1 Instalar dependências
```bash
cd frontend
npm install
```
### 2 Criar `.env`
```ini
VITE_API_URL=http://localhost:8080
```
### 3 Rodar projeto
```bash
npm run dev
```
URL:
```
http://localhost:5173
```
---
# 6 Configurações de Ambiente
### Variáveis globais
| Variável | Descrição |
|----------|-----------|
| JWT_SECRET | Chave JWT |
| CONFIG_REPO_URI | Repositório de config |
| DB_HOST / DB_PORT | Host e porta |
| DB_USERNAME / DB_PASSWORD | Credenciais |
### Bancos
```sql
CREATE DATABASE db_auth;
CREATE DATABASE db_product;
CREATE DATABASE db_order;
```
### Discovery
```ini
spring.application.name=<nome-do-serviço>
eureka.client.serviceUrl.defaultZone=http://localhost:8761/eureka/
```