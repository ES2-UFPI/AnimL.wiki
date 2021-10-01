# Visão Geral
AnimL segue o padrão arquitetural em camadas. Onde, três camadas foram adotadas: Visualização, Lógica e Dados.

A camada de Visualização representa a interface com que o cliente da aplicação interagirá. Ela é responsável por exibir os dados da aplicação de forma inteligível e intuitiva pelo cliente, além de receber os eventos acionados por esse e tratá-los adequadamente (geralmente, chamando uma outra entidade, mas também é possível que os eventos alterem apenas a visualização e não os dados), a camada da Lógica é responsável por implementar as regras da aplicação e verificar a validade ou invalidade das ações que os usuários tentam tomar. Por exemplo: O usuário tentar criar um perfil com um nome igual ao de um perfil que ja exista, a camada de Dados interage com o banco de dados da aplicação diretamente. Ela pode ler, alterar ou deletar os dados da aplicação.

A comunicação entre as três camadas deverá se dar apenas por meio das regas estabelecidas, como por exemplo, a camada de interface se comunica com a camada de dados por meio da camada logica.Sendo assim, a camada de interface n se comunica diretamente com a camada de dados e vice versa.

# Camadas
## Camada de Logica
A camada Lógica correspondem às principais classes de dados do produto. Cada um deles é responsável pela lógica relacionada àquela classe específica. Eles todos fazem parte de uma estrutura Lógica maior, que é responsável por, então, distribuir suas verificações e operações aos módulos adequados e, então, comunicar-se com a camada de Visualização ou a camada de Dados ou receber os resultados dos módulos.

## Camada de Interface
A camada de interface é subdividida nas partes Página Inicial, Filtragem e busca, Notificações e Mensagens. Essas partes não necessariamente são separadas umas das outras: elas foram assim divididas porque lidam, cada uma, com conceitos particulares que merecem uma especialização maior. As partes também podem incluir mais de um componente ou página (relacionados entre si). A parte 'Filtragem e busca' lida com a navegação pela categoria de produtos, aplicação de filtros e a busca por um produto específico pelo usuário. As partes de Notificação e Mensagem não constituiem páginas completas, mas apenas abas onde o usuário pode ver suas notificações e interagir com outros usuários por meio de mensagens, respectivamente.

## Camada de Dados
A camada de dados esta dividida de forma similar à da camada Lógica, toda a comunicação com este pelo front-end da aplicação ocorrerá por meio de uma única interface.

# Detalhes de Implementação

AQUI ERA PRA SER OS DIAGRAMA !!!!!!
