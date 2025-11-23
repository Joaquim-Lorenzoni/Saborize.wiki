## Testes Unitários: 

Os testes unitários tiveram como objetivo verificar se as menores partes da aplicação especialmente funções e métodos responsáveis pelas regras de negócio estavam funcionando corretamente de forma isolada. Como o Saborize possui operações essenciais relacionadas à fluxo de compra, validação de dados e autenticação, garantir o correto funcionamento dessas unidades foi fundamental para evitar falhas em etapas mais complexas do sistema.

Para isso, foram realizados testes que avaliam comportamentos específicos de cada componente, sem dependência do banco de dados ou de outros serviços. Esses testes permitiram validar a lógica individual de forma rápida, possibilitando identificar erros ainda nas fases iniciais do desenvolvimento.

Entre os pontos testados, destacam-se:

Criação de usuário: Foram testados métodos responsáveis por validar e criar um novo usuário no sistema.

Login de usuário: Para o login, os testes avaliaram a lógica interna de autenticação.

Criação de planos: Os métodos responsáveis pela criação e validação de planos de assinatura também foram testados.

Adição de itens ao carrinho: Essa etapa garantiu que as funções que manipulam o carrinho funcionassem de forma isolada.

Finalização de compra: Por fim, os métodos responsáveis por concluir a compra foram testados sem dependência externa.

A execução desse conjunto de testes demonstrou que as unidades de código avaliadas apresentaram comportamento consistente e adequado, reduzindo a probabilidade de falhas durante a integração entre os módulos do sistema e aumentando a confiabilidade geral do aplicativo.


## Testes de Integração:

Os testes de integração foram realizados com o objetivo de verificar se os diferentes módulos do sistema funcionam corretamente quando executados em conjunto, garantindo que a comunicação entre os componentes ocorra de forma consistente e sem falhas. Como o Saborize é baseado na venda de assinaturas, foi fundamental validar o fluxo completo que envolve pesquisa de planos, seleção da assinatura, autenticação e geração de cupons.

Durante essa etapa, avaliamos principalmente a integração entre o backend e o banco de dados, além da comunicação entre os serviços internos responsáveis por autenticação, gerenciamento de assinaturas e entrega de cupons. Foram criados cenários simulados que reproduzem o uso real do aplicativo, verificando desde a busca por planos até a confirmação da assinatura.

Entre os testes executados, destacam-se:

Processo de assinatura: testamos o fluxo completo de contratação, validando se os dados enviados pelo usuário chegam corretamente ao serviço de assinaturas e se são gravados no banco de dados sem inconsistências.

Integração com o serviço de autenticação: confirmamos se o login e a validação do token permitem acesso somente para usuários autenticados, garantindo que operações sensíveis, como contratação e visualização de cupons, ocorram de forma segura.

Os resultados desse conjunto de testes demonstraram que os componentes do sistema conseguem operar de maneira integrada sem erros críticos, assegurando que o usuário final tenha uma experiência contínua, desde a escolha da assinatura até o recebimento dos benefícios do plano.
