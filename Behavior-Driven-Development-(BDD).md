# Behavior Driven Development 
O BDD é um conjunto de práticas da Engenharia de Software que tem como propósito melhorar a qualidade do código e a entrega de um software correto. O BDD baseia-se em técnicas de desenvolvimento ágil e lean que visam a colaboração entre os desenvolvedores e diferentes envolvidos no processo de verificação e validação.

O BDD propõe o uso de uma linguagem que é entendível por todos os stakeholders. Desta forma, todos os envolvidos vão utilizar essa linguagem para descrever as funcionalidades do software, que serão descritas em vários arquivos que terminam com o sufixo .feature. Uma das ideias do BDD é utilizar estes arquivos como uma forma de documentação e também para testar os vários comportamentos do software.

As features e os cenários dela descrevem os requisitos do software e serão usadas como casos de teste. Cada arquivo .feature será responsável por descrever um ou mais cenários.

Os cenários são compostos de várias regras e cada regra pode ser mapeada a um método que vai verificar se ela é executada corretamente. 

# Gherkin
Para a criação dos cenários é utilizada linguagens que podem ser entendidas por todos os stakeholders, um exemplo é a linguagem Gherkin.

Uma feature, utilizando o Gherkin, pode ser especificada da seguinte forma [(gherkin reference)](https://cucumber.io/docs/gherkin/reference/):

**Feature**: breve descrição da funcionalidade

**Scenario**: descrição de um cenário específico da funcionalidade.

&nbsp;&nbsp;&nbsp;&nbsp;**Given** uma pre-condição

&nbsp;&nbsp;&nbsp;&nbsp;**And** outra pre-condição

&nbsp;&nbsp;&nbsp;&nbsp;**When** ocorre uma ação

&nbsp;&nbsp;&nbsp;&nbsp;**And** outra ação ocorre

&nbsp;&nbsp;&nbsp;&nbsp;**Then** é obtido um resultado testável

### Explicação detalhada das keywords

#### Feature
 O propósito da keyword feature é dar uma descrição de alto nível de uma funcionalidade do sistema e agrupar os cenários relacionados a esta feature.
#### Scenario
A keyword Scenario descreve uma regra de negócio da funcionalidade e é composto por várias regras Given/When/Then.
#### Given 
Define um estado inicial antes de começar a testar. Nesta etapa podem ser feitas instâncias de objetos, configurações de banco de dados, busca por uma página da web, entre outras configurações necessárias para deixar o sistema em um estado inicial. No caso da simulação, na etapa Given são feitas todas as configurações dos cenários necessárias para executar corretamente a simulação.
#### When
Define um evento ou uma ação que será realizada no sistema que está sendo testado. Esta ação pode ser feita por uma pessoa ou por um outro sistema. 
#### Then 
Descreve o resultado esperado da execução das etapas anteriores. Nesta etapa será realizado o assert para verificar se o output recebido é igual ao output que era esperado.
#### And
Serve como um sinônimo para o passo anterior a ele e é utilizado para evitar várias escritas do Given/When/Then.