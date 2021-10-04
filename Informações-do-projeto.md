# Detalhamento dos Módulos

![](https://sites.google.com/site/amignon/poo2/arquitetura-em-3-camadas/tres_camadas.png?attredirects=0)

# Camada de Visualização
Normalmente é usada pra montar sua página, onde encontramos vários componentes, manipulação de estado, eventos e requests.

![](https://i.ibb.co/tBj9CJS/Screenshot-3.png)
Este é o cerne do nosso aplicativo.
A camada de Visualização é subdivida em 2 módulos: Navegação, Contas. Todos esses módulos ficam contidos dentro de uma Visualização Principal, que acompanha o usuário para onde ele for na aplicação. Cada página terá um diretório de “componentes”. Isso conterá todos os componentes exigidos apenas por esta página.

# Camada de Serviço
Os serviços são para gerenciar todas as solicitações de API. Você pode vê-los como uma ponte ou um adaptador entre as APIs do servidor de banco de dados e a camada de visualização (páginas e componentes) de nosso aplicativo.

# Camada de Logica

É composta pelo repositório das informações e as classes que as manipulam. Esta camada recebe as requisições da camada de negócios e seus métodos executam essas requisições em um banco de dados. Uma alteração no banco de dados alteraria apenas as classes da camada de dados, mas o restante da arquitetura não seria afetado por essa alteração.

# Padrões de Projeto
A interface que os componentes da camada de Visualização esperam receber nem sempre corresponde às interfaces retornadas pela camada da Lógica. Pode haver, por exemplo, informação que é desnecessária para determinado componente ou um tipo de dado que é definido de forma diferente dentro do componente por questões de legibilidade ou prevenção de confusão com outros tipos de dados. Por tal razão, foi escolhido o padrão estrutural Adapter.

Além disso, um padrão que é utilizado em praticamente todos os componentes da camada de Visualização é o padrão comportamental State, que serve para alterar o comportamento da interface conforme as mudanças iniciadas pelo usuário ou por outras camadas. Esse padrão é implementado nativamente pelo framework React.