# Performance

O sistema foi projetado para garantir baixa latência e alta disponibilidade, utilizando estratégias de cache e padrões de resiliência.

## Estratégia de Caching:

Utilizamos a biblioteca Caffeine (implementada no currency-service e product-service) para armazenar dados frequentemente acessados em memória RAM.

Isso reduz drasticamente o tempo de resposta para consultas repetitivas (ex: listagem de planos e cotação de moedas), evitando chamadas desnecessárias ao banco de dados ou APIs externas.

## Resiliência e Falhas (Circuit Breaker):

Implementamos o padrão Circuit Breaker com Resilience4j.

Caso um serviço externo (como a API do Banco Central) ou interno esteja lento ou indisponível, o sistema aciona um método de fallback imediato, retornando uma resposta padrão ou armazenada em cache, garantindo que o usuário não fique "travado" esperando uma resposta que vai falhar (Timeouts controlados).

## Benchmarks Esperados:

Rotas com Cache (ex: Catálogo): Tempo de resposta esperado < 50ms.

Rotas Transacionais (ex: Checkout): Tempo de resposta esperado < 500ms.

Conversão de Moeda: Processamento instantâneo via cache local, eliminando a latência de rede externa na maioria das requisições.

# Segurança

## Auth-Service

O Auth-Service atua como o ponto central de segurança da aplicação. Ele é responsável por:

- Validar credenciais de usuários.

- Gerar e gerenciar tokens de autenticação (JWT).

- Controlar o acesso às rotas protegidas.

- Aplicar as validações necessárias usando DTOs.

Essa separação em um serviço dedicado aumenta a segurança ao isolar a lógica crítica da aplicação.

## Uso de DTO (Data Transfer Object) na Validação de Dados

O projeto utiliza DTOs para controlar e validar os dados recebidos e enviados pelo backend.

Funções do DTO no contexto de segurança:

- Evitar exposição indevida das entidades internas do sistema.

- Restringir os campos que podem ser enviados pelo cliente.

- Filtrar dados sensíveis, como senhas ou permissões internas.

- Padronizar a comunicação, reduzindo riscos de ataques como mass assignment.

- Aplicar validações obrigatórias, garantindo que somente dados corretos alcancem o Auth-Service.

Exemplo: no processo de login, o DTO garante que apenas email e senha sejam recebidos, bloqueando qualquer dado adicional enviado de forma mal-intencionada.

## Autenticação e Autorização com JWT (JSON Web Token)

A autenticação da aplicação é feita por meio de JWT, um padrão seguro e amplamente utilizado em APIs REST.

Como o JWT se aplica em nosso aplicativo:

- Após o login, o Auth-Service gera um token contendo identificadores do usuário e o tempo de expiração.

- O token é assinado digitalmente com uma chave secreta do servidor, garantindo que não possa ser modificado.

- O cliente envia o JWT em cada requisição às rotas protegidas.

- O Auth-Service valida a assinatura e a expiração do token antes de liberar o acesso.


## Criptografia das Senhas

- Senhas nunca são armazenadas em texto puro no banco de dados.

- O Auth-Service aplica hash criptográfico (ex.: bcrypt ou outro algoritmo adequado) antes de salvar as credenciais. Dessa forma:

- Mesmo com acesso ao banco, um invasor não consegue saber a senha real.

- O hash não pode ser revertido.

- Cada senha é armazenada com salt, dificultando ataques de força bruta ou rainbow tables.

# Escalabilidade

A arquitetura de Microservices foi escolhida especificamente para permitir que o Saborize cresça horizontalmente conforme a demanda de usuários aumenta.

## Escalabilidade Horizontal Independente:

Como os serviços são desacoplados (Auth, Product, Order), é possível escalar apenas os componentes que estão sob maior carga.

Exemplo: Em um dia de Black Friday, podemos subir 10 novas instâncias do order-service para processar vendas, sem precisar gastar recursos duplicando o auth-service.

### Service Discovery (Eureka):

O uso do Netflix Eureka Server permite que novas instâncias de serviços sejam adicionadas dinamicamente à infraestrutura. O API Gateway reconhece automaticamente as novas instâncias sem necessidade de reinicialização ou reconfiguração manual.

### Arquitetura Stateless (Sem Estado):

O uso de JWT para autenticação torna a aplicação stateless. Isso significa que qualquer instância do serviço pode atender a qualquer usuário, pois a validação do token não depende de uma sessão presa na memória do servidor. Isso é fundamental para permitir o balanceamento de carga eficiente.

### Separação de Dados:

Cada microserviço possui seu próprio banco de dados (db_auth, db_product, db_order). Isso distribui a carga de I/O (leitura e escrita), evitando que um único banco de dados centralizado se torne o gargalo do sistema.

# Usabilidade

Nosso aplicativo tem um público alvo muito amplo, desde jovens até pessoas mais velhas. Dessa forma, precisamos de um sistema que seja simples, objetivo e claro em sua usabilidade. Dentre as características principais de nossa interface estão:

- Abordagem minimalista, evitando elementos visuais desnecessários que possam gerar confusão.
- Fluxos e padrões já conhecidos por usuários frequentes de aplicativos, facilitando a compreensão e reduzindo o esforço necessário para navegar pelo sistema.
- Clareza das informações, ícones, comandos e organização adequada dos elementos na interface.

Tendo como o objetivo deixar a navegação a mais fluida e clara possível para nossos usuários.