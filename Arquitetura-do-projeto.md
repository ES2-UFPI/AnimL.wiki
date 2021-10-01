# Visão Geral
AnimL segue o padrão arquitetural em camadas. Onde, três camadas foram adotadas: Visualização, Lógica e Dados.

A camada de Visualização representa a interface com que o cliente da aplicação interagirá. Ela é responsável por exibir os dados da aplicação de forma inteligível e intuitiva pelo cliente, além de receber os eventos acionados por esse e tratá-los adequadamente (geralmente, chamando uma outra entidade, mas também é possível que os eventos alterem apenas a visualização e não os dados).

A camada da Lógica é responsável por implementar as regras da aplicação e verificar a validade ou invalidade das ações que os usuários tentam tomar. Por exemplo: O usuário tentar criar um perfil com um nome igual ao de um perfil que ja exista.

A camada de Dados interage com o banco de dados da aplicação diretamente. Ela pode ler, alterar ou deletar os dados da aplicação.

A comunicação entre as três camadas deverá se dar apenas por meio das regas estabelecidas, como por exemplo, a camada de interface se comunica com a camada de dados por meio da camada logica.Sendo assim, a camada de interface n se comunica diretamente com a camada de dados e vice versa.

