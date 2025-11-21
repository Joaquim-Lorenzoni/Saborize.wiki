Esta seção descreve os procedimentos operacionais para manter a saúde do ecossistema de microsserviços do Saborize.

# Logs de Erros
Como a aplicação roda em arquitetura de microsserviços containerizados (ou via IDE), os logs são centralizados na saída padrão (STDOUT). O Spring Boot utiliza o Logback por padrão para formatar essas mensagens.

***

### Onde encontrar:

**Ambiente de Desenvolvimento (IDE):** Console do Eclipse/IntelliJ.

**Ambiente Docker:** Através do comando de logs do container.

**Como interpretar:** Os logs seguem o padrão: DATA HORA NIVEL PID --- [THREAD] CLASSE : MENSAGEM.

**INFO:** Operações normais (ex: inicialização de serviço, registro no Eureka).

**WARN:** Alertas que não param o sistema (ex: falha temporária de conexão com API externa).

**ERROR:** Falhas críticas (ex: Internal Server Error 500, falha de conexão com banco de dados).

## Exemplo de comando para visualizar logs em tempo real:


Visualizar logs do product-service (últimas 100 linhas e acompanhando em tempo real)
docker logs -f --tail 100 product-service


# Monitoramento
O monitoramento da integridade dos serviços é realizado através de ferramentas nativas do ecossistema Spring Cloud.

### 1. Painel do Eureka (Service Discovery): A ferramenta principal para verificar se os microsserviços estão "Vivos" (UP).

Acesso: Navegar para http://localhost:8761.

O que verificar: A seção "Instances currently registered with Eureka". Todos os serviços (AUTH-SERVICE, PRODUCT-SERVICE, etc.) devem estar listados com o status UP.

***


### 2. Health Checks (Spring Boot Actuator): Cada microsserviço expõe um endpoint de saúde que verifica a conectividade com o banco de dados e disco.

Endpoint: /actuator/health

Exemplo de Teste:


curl http://localhost:8765/actuator/health
Resposta esperada: {"status":"UP"}


# Procedimentos de Backup
O Saborize utiliza o PostgreSQL. Como cada microsserviço possui seu próprio banco de dados isolado (db_auth, db_product, db_order), os backups devem ser realizados individualmente.

Como fazer Backup (Dump): Utiliza-se o utilitário pg_dump diretamente no container ou servidor de banco de dados.


Exemplo: Backup do banco de dados de Produtos
Sintaxe: docker exec -t [container_db] pg_dump -U [usuario] [nome_banco] > [arquivo_saida]

docker exec -t db_product pg_dump -U postgres db_product > backup_produtos_$(date +%F).sql
Como Restaurar Dados: Utiliza-se o utilitário psql.


Exemplo: Restaurar o banco de dados de Produtos
Atenção: Isso sobrescreverá os dados atuais.

cat backup_produtos_2025-11-20.sql | docker exec -i db_product psql -U postgres -d db_product

# Como Reportar Bugs
Para manter a organização do projeto, todos os bugs devem ser reportados através da aba "Issues" no repositório do GitHub.

## Template padrão para abertura de Issue:

Título: [Serviço Afetado] Descrição curta do erro (Ex: [Order-Service] Erro 500 ao finalizar compra com moeda USD).

**Descrição:** O que você estava tentando fazer?

### Passos para Reproduzir:

Logar como usuário comum.

Adicionar item ao carrinho.

Clicar em finalizar.

**Comportamento Esperado:** O pedido deveria ser criado.

**Comportamento Atual:** O sistema retornou erro e não gerou ID de pedido.

**Evidências:** Prints da tela ou cópia do Log de Erro (ver seção Logs de Erros).