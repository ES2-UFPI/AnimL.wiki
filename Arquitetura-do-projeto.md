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

# Tecnologia Trabalhada
Tendo em vista que o projeto se trata de uma aplicação web, a linguagem escolhida para ser utilizada é JavaScript. A estrutura das páginas segue o padrão HTML e suas estilizações são definidas usando CSS.

Para tornar o desenvolvimento mais fluido, o framework React é utilizado por toda a aplicação e é a partir dele que são geradas todas as páginas e componentes da interface. O React geralmente é utilizado em conjunto com o JSX, uma extensão de sintaxe para o JavaScript que permite incorporar elementos HTML à linguagem. Dessa forma, em vez de separar os elementos por tecnologia (HTML e JavaScript), pode-se separá-los pela área em que atuam. Esse projeto também faz o uso de JSX.

Existem algumas bibliotecas que acompanham e estão intimamente relacionadas ao React no projeto, por isso elas foram incluídas nesta seção e não na parte de 'Visão Geral'. Uma delas é a ferramenta create-react-app. Essa ferramenta é usada no CLI para automatizar a criação de uma aplicação React, já incluindo nela vários pacotes úteis. Dentre alguns dos pacotes incluídos estão webpack, que gerencia e organiza todas as dependências da aplicação, ESLINT, responsável por analisar o código JavaScript e apontar errors nele, o que é muito útil durante a codificação e Babel, responsável por 'transpirar' o código, isto é, fazer com que ele seja compatível com navegadores que não dão suporte a determinadas sintaxes JavaScript mais recentes.

Para que a aplicação mantenha um estado centralizado, que é visível a todas as partes do front-end, é utilizada a biblioteca Redux, aliada à sua forma incorporada no React, React Redux. Embora o React já cuide da maioria dos 'estados' da aplicação, existem alguns pontos que precisam ser comuns a todos os componentes, mesmo que nenhum deles esteja contido no outro. Por exemplo, quando um usuário é logado no sistema, todos os componentes devem ter acesso às informações do usuário logado, para que possam adaptar seu conteúdo conforme tais informações.

A aplicação inicialmente criada com create-react-app é uma aplicação de apenas uma página. Porém, como se deseja que o Brechonline seja composto por várias páginas, tornando possível para os usuários acessarem, por exemplo, a página específica de um produto por meio de um link, utiliza-se a biblioteca React Router para gerenciar essa divisão em páginas.

Uma outra ferramenta usada no desenvolvimento da aplicação é Prettier. Prettier automatiza o processo de conformidade do código a um determinado estilo, seja isso em JavaScript, HTML ou CSS. Assim, o código torna-se bem mais legível e limpo aos outros desenvolvedores e não é preciso que ninguém decore todas as regras de estilização decididas pela equipe, elas podem ser incorporadas às configurações da ferramenta.

No que tange ao back-end da aplicação, o serviço Firebase, do Google, foi escolhido como o responsável pela persistência dos dados. O Firebase pode ser subóptimo quando se está trabalhando com aplicações mais complexas, com vários tipos diferentes de dados e relações entre eles; porém, como o Brechonline conta apenas com 5 classes principais e se trata de um serviço simples de compra e venda entre usuários, o Firebase é suficiente para as necessidades da aplicação.

Por fim, para o deploy, é utilizado o GitHub Pages.
