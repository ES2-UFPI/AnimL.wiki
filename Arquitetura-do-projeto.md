## MVC
A estrutura Model-View-Controller (MVC) é um padrão arquitetônico que separa um aplicativo em três componentes lógicos principais: Model, View e Controller. Daí a abreviatura MVC. Cada componente de arquitetura é construído para lidar com aspectos específicos de desenvolvimento de um aplicativo. O MVC separa a lógica de negócios e a camada de apresentação uma da outra. Era tradicionalmente usado para interfaces gráficas de usuário (GUIs) de desktop. Hoje em dia, a arquitetura MVC em tecnologia da web se tornou popular para projetar aplicativos da web, bem como aplicativos móveis.

### Aqui está a arquitetura detalhada da estrutura MVC:
![App Screenshot](https://cdn.guru99.com/images/1/122118_0445_MVCTutorial1.png)

### View
Uma View é a parte do aplicativo que representa a apresentação dos dados. As Views são criadas pelos dados coletados dos dados do modelo. Uma View solicita que o modelo forneça informações para que reenvie a apresentação de saída ao usuário. A View também representa os dados de gráficos, diagramas e tabelas. Por exemplo, qualquer View do cliente incluirá todos os componentes da IU, como caixas de texto, menus suspensos, etc.

### Controller
O Controller é a parte do aplicativo que lida com a interação do usuário. O Controller interpreta as entradas do mouse e do teclado do usuário, informando o modelo e a visualização a serem alterados conforme apropriado. Um controlador envia comandos ao modelo para atualizar seu estado (por exemplo, salvando um documento específico). O controlador também envia comandos para sua view associada para alterar a apresentação da view.

### Model
O componente do Model armazena dados e sua lógica relacionada. Ele representa os dados que estão sendo transferidos entre os componentes do controlador ou qualquer outra lógica de negócios relacionada. Por exemplo, um objeto Controller recuperará as informações do cliente do banco de dados. Ele manipula os dados e os envia de volta ao banco de dados ou os usa para renderizar os mesmos dados.

## Diagrama de implantação
Diagrama de implantação do AnimL:
![App Screenshot](https://i.ibb.co/sCH4qxM/Screenshot-2021-09-29-22-11-00.png)
O dispositivo cliente acessando atrávez de interface web  se comunicará com a aplicação servidor REST API que por sua vez utiliza de dados recebidos do banco de dados como base para suas funcionalidade, estabelencendo uma cooperação entre esses três agentes.

