# Changelog do projeto:

- Aqui está o registro de todas as alterações feitas no software por versão, com descrições das funcionalidades adicionadas, removidas ou modificadas.
### Versões
- Versão 3.0 = 11-2025
- Versão 2.0 = 10-2025
- Versão 1.0 = 09-2025

# Versão 3.0

## Back-End

### Integração com Docker
- Integração dos arquivos Docker em todos os microservices.  
- Configuração final do ambiente Docker para execução completa do ecossistema.  

---

# Versão 2.0

## Back-End

### Estrutura e Integração de Serviços
- Integração do Back-End pré-existente, adaptando-o para o Projeto **Saborize**.  
- Inclusão dos arquivos Docker em cada microservice.  
- Migração e reorganização das pastas `Back-end/`.  
- Remoção de diretórios temporários após migração.  

### Autenticação e Segurança
- Implementação de autenticação via **JWT** no `Product-Service`.  
- Criação da `WsProductController` com métodos `GET`, `PUT` e `DELETE`.  
- Proteção de rotas no **Gateway-Service** com **JWT Token**.  
- Integração do **Auth-Service**, permitindo cadastro e login de usuários.  

### Integrações e Comunicação
- Importação do **Order-Service**.  
- Adição de rotas públicas no `Product-Service`.  
- Implementação do **Gateway-Service**, conectando `currency-service` e `product-service`.  

### Banco de Dados
- Atualização da entidade `Product` com novo atributo e aplicação de migration.  

### Desempenho e Resiliência
- Implementação de **Cache Caffeine** no `Product-Service` e `Currency-Service`.  
- Aplicação de **Circuit Breaker** e **Fallback** com **Resilience4j**.  

### Comunicação Externa
- `Currency-Service` integrado à **API do Banco Central do Brasil** para conversões.  
- Implementação de **Fallback** para falhas em APIs externas.  

### Arquitetura Distribuída
- Conexão de todos os microservices ao **Eureka Server**.  
- `Product-Service` agora consome `Currency-Service` via **OpenFeign**.  

---

# Versão 1.0

## Back-End

### Novos Microservices
- Criação do **Currency-Service**, aceitando parâmetros via Path (porta 8100).  
- Início e configuração do **Product-Service**, com banco de dados configurado e populado.  
- Implementação do repositório e controller do `Product-Service`.  

### Estrutura e Configuração
- Separação das configurações de **Cliente** e **Servidor** em serviços distintos.  
- Correções gerais em atividades anteriores.  

### Funcionalidades Iniciais
- Ajustes para permitir captura de dados via **GET (Path)** e **POST (Body)**.  

### Início do Projeto
- Projeto **Maven** inicializado com a primeira Controller (`GreetingController`).  

---
