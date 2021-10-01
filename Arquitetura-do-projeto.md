## Visão Geral
O sistema do AnmL segue o padrão arquitetural em camadas. Nesse casos, três camadas foram adotadas: Visualização, Lógica e Dados.

A camada de Visualização representa a interface com que o cliente da aplicação interagirá. Ela é responsável por exibir os dados da aplicação de forma inteligível e intuitiva pelo cliente, além de receber os eventos acionados por esse e tratá-los adequadamente (geralmente, chamando uma outra entidade, mas também é possível que os eventos alterem apenas a visualização e não os dados).

A camada da Lógica é responsável por implementar as regras da aplicação e verificar a validade ou invalidade das ações que os usuários tentam tomar. 

A camada de Dados interage com o banco de dados da aplicação diretamente. Ela pode ler, alterar ou deletar os dados da aplicação.

A comunicação entre as três camadas deverá se dar apenas nas direções indicadadas pelo diagrama. Isto é, a camada de Visualização não pode interagir com a camada de Dados diretamente, é sempre necessária a intervenção da camada Lógica. A razão disso se dá pelo fato de que, por descuido ou até por malícia, um cliente pode tentar alterar os dados da aplicação de forma que as regras desta sejam violadas; assim, a camada Lógica deve primeiro verificar a validade de uma determinada operação antes de passá-la para a camada de Dados.


## Diagrama de implantação
Diagrama de implantação do AnimL:
![App Screenshot](https://i.ibb.co/sCH4qxM/Screenshot-2021-09-29-22-11-00.png)
O dispositivo cliente acessando atrávez de interface web  se comunicará com a aplicação servidor REST API que por sua vez utiliza de dados recebidos do banco de dados como base para suas funcionalidade, estabelencendo uma cooperação entre esses três agentes.

