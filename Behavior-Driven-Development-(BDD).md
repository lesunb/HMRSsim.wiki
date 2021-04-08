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

# How to create scenarios and tests using the BDD specification language 
It is possible to create specifications for a robotic mission (scenarios) using a BDD specification language, in which case Gherkin will be used. For this we will use the _pytest-bdd_ library. 

The description of the scenarios will be made in a `.feature` file. Each `.feature` file is responsible for a certain functionality, and in that file it can describe various scenarios related to that particular functionality. The scenarios can be described as several _Given_, _When_ and _Then_ steps.

The _Given_ steps will be used for setting up the scenarios, for example, instantiating a simulation, defining the necessary systems, adding components. The _When_ step is responsible for running the simulation. Finally, the _Then_ step is used to verify that the result of the execution came as expected. 

In this project, the features are present in the **tests/features** folder. For each `.feature` file in that folder, there is a test file present in the **tests/step_defs** folder that checks each _Given_, _When_, _Then_ step for each feature scenario. 

There are also auxiliary methods to help create the scenarios and to help make the asserts. 

The methods for creating scenarios are present in the file `ScenarioCreationHelper.py` in the folder **tests/helpers** and the class has methods to add components, to add POIs (Point of Interest), to add events, to add systems to the simulation, among others.

The methods to help with assertions are present in the file `AssertionHelper.py` also in the folder **tests/helpers**. The AssertionHelper class has several methods, among them, a method to verify that the camera has detected the person, a method to verify that the robot approximated a person, a method to verify if a collision has occurred, a method to verify if an entity is in a specific POI. 

The simulations maps are made using the drawio. Examples of maps are present in the **tests/data** folder and in the **simulator/resources/map** folder. 

To create a test using the BDD, you will first create a scenario, for example, the following scenario describes a robot in position 1.1 that remains stationary throughout the simulation, when the simulation is finished and a check is made, the robot needs be in position 1.1, otherwise an error has occurred. Example file: **tests/feature/single_static_robot.feature**

```
Feature: Single Static Robot
Scenario: Single static robot
   Given a map with one room
   And a robot with id 'robot' in position '1,1' inside the room
   When the robot stay still
   Then the robot with id 'robot' is in '1,1'
```

Soon after, a test file will be created to execute and verify each step present in the scenario above. Example file: **tests/step_defs/test_single_static_robot.py**. 

```
scenarios('../features/single_static_robot.feature')
 
@pytest.fixture
def scenario_helper(simulation):
   return ScenarioCreationHelper(simulation)
 
@pytest.fixture
def assertion_helper(simulation):
   return AssertionHelper(simulation)
 
@given("a map with one room", target_fixture="simulation")
def map_with_one_room():
   config = {
       "context": "tests/data",
       "map": "one_room_map.drawio",
       "FPS": 60,
       "DLW": 10,
       "duration": 10
   }
   simulation = Simulator(config)
   return simulation
 
@given(parsers.parse("a robot with id '{robot}' in position '{position}' inside the room"))
def a_robot_in_given_position(scenario_helper: ScenarioCreationHelper, robot, position):
   pos = position.replace(' ', '').split(',')
   scenario_helper.set_position(robot, int(pos[0]), int(pos[1]))
 
@when("the robot stay still")
def stay_still(simulation):
   simulation.run()
 
@then(parsers.parse("the robot with id '{robot}' is in '{position}'"))
def check_the_robot_is_in_position(assertion_helper: AssertionHelper, robot, position):
   pos = position.replace(' ', '').split(',')
   assert assertion_helper.is_in_position(robot, (int(pos[0]),int(pos[1])))
```

The first step _Given_ instantiates a simulation that uses a `one_room_map.drawio` map present in the **tests/data** folder. The second step Given configures the robot to be in position 1,1.

The _When_ step will run the simulation.

The _Then_ step will check if the robot is located at position 1,1. 

Remembering that it is also necessary to create the drawio map with the robot and everything that is necessary. 

After creating the scenario and the tests, just run pytest to check if everything is going through. .