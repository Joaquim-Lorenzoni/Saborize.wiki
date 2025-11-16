# Glossário

## Termos Técnicos

### API (Application Programming Interface)

Conjunto de regras e padrões que permite que sistemas ou serviços
diferentes se comuniquem entre si.

### REST API (Representational State Transfer)

Estilo de arquitetura de APIs baseado em princípios simples de
requisição/resposta usando HTTP, permitindo operações como GET, POST,
PUT e DELETE.

### Microservices (Microsserviços)

Arquitetura onde a aplicação é dividida em pequenos serviços
independentes que se comunicam via rede.

### Gateway API

Ponto de entrada unificado que redireciona requisições para os
microsserviços corretos, podendo aplicar lógica de segurança,
autenticação e roteamento.

### Autenticação OAuth

Protocolo de autorização que permite que um usuário conceda acesso
limitado a recursos sem compartilhar sua senha diretamente com o
aplicativo.

### JWT (JSON Web Token)

Token compacto em formato JSON usado para autenticação entre cliente e
servidor. Permite validar a identidade do usuário de forma segura.

### Cache

Mecanismo para armazenar dados temporários e acelerar o acesso a
informações repetidas (ex.: Caffeine Cache).

### Circuit Breaker

Padrão de resiliência que interrompe chamadas a um serviço instável para
impedir sobrecarga e manter o sistema funcionando.

### Fallback

Ação padrão executada quando uma comunicação externa falha, garantindo
que o sistema responda mesmo sem o serviço principal.

### Service Discovery

Mecanismo que permite que microsserviços encontrem uns aos outros
automaticamente (ex.: Eureka Server).

### Load Balancing (Balanceamento de carga)

Distribuição automática do tráfego entre múltiplas instâncias de um
serviço para melhorar escalabilidade e estabilidade.

### Migration (Migração de Banco de Dados)

Alterações estruturais versionadas no banco de dados, geralmente usadas
para criar tabelas, adicionar colunas, etc.

### Container

Unidade isolada que empacota uma aplicação com todas as suas
dependências (ex.: Docker).