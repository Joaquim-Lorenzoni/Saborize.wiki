# Requisitos não funcionais

## Performance: Tempo de resposta esperado e benchmarks de desempenho.

## Segurança: Medidas de segurança implementadas, como autenticação e criptografia.

### Auth-Service

O Auth-Service atua como o ponto central de segurança da aplicação. Ele é responsável por:

- Validar credenciais de usuários.

- Gerar e gerenciar tokens de autenticação (JWT).

- Controlar o acesso às rotas protegidas.

- Aplicar as validações necessárias usando DTOs.

Essa separação em um serviço dedicado aumenta a segurança ao isolar a lógica crítica da aplicação.

### Uso de DTO (Data Transfer Object) na Validação de Dados

O projeto utiliza DTOs para controlar e validar os dados recebidos e enviados pelo backend.

Funções do DTO no contexto de segurança:

- Evitar exposição indevida das entidades internas do sistema.

- Restringir os campos que podem ser enviados pelo cliente.

- Filtrar dados sensíveis, como senhas ou permissões internas.

- Padronizar a comunicação, reduzindo riscos de ataques como mass assignment.

- Aplicar validações obrigatórias, garantindo que somente dados corretos alcancem o Auth-Service.

Exemplo: no processo de login, o DTO garante que apenas email e senha sejam recebidos, bloqueando qualquer dado adicional enviado de forma mal-intencionada.

### Autenticação e Autorização com JWT (JSON Web Token)

A autenticação da aplicação é feita por meio de JWT, um padrão seguro e amplamente utilizado em APIs REST.

Como o JWT se aplica em nosso aplicativo:

- Após o login, o Auth-Service gera um token contendo identificadores do usuário e o tempo de expiração.

- O token é assinado digitalmente com uma chave secreta do servidor, garantindo que não possa ser modificado.

- O cliente envia o JWT em cada requisição às rotas protegidas.

- O Auth-Service valida a assinatura e a expiração do token antes de liberar o acesso.


### Criptografia das Senhas

- Senhas nunca são armazenadas em texto puro no banco de dados.

- O Auth-Service aplica hash criptográfico (ex.: bcrypt ou outro algoritmo adequado) antes de salvar as credenciais. Dessa forma:

- Mesmo com acesso ao banco, um invasor não consegue saber a senha real.

- O hash não pode ser revertido.

- Cada senha é armazenada com salt, dificultando ataques de força bruta ou rainbow tables.

## Escalabilidade: Como o sistema está preparado para lidar
com o aumento de carga e usuários.

## Usabilidade: Aspectos de design que tornam o software
fácil de usar.

Exemplo: este capítulo pode descrever que o sistema deve
suportar até 10.000 usuários simultâneos, garantir que os
dados estejam protegidos com criptografia AES-256, e que
o tempo de resposta para uma solicitação de tarefa não
deve exceder 1 segundo.