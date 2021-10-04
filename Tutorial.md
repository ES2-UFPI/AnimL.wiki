#  Preparando o ambiente

# Node
Node.js é uma plataforma construída no tempo de execução do JavaScript do Chrome para construir facilmente aplicativos de rede rápidos e escaláveis. O Node.js usa um modelo de I/O sem bloqueio e orientado por eventos que o torna leve e eficiente, perfeito para aplicativos em tempo real com grande quantidade de dados que são executados em dispositivos distribuídos. Node.js é um ambiente de tempo de execução de plataforma cruzada de código aberto para o desenvolvimento de aplicativos do lado do servidor e de rede. Os aplicativos Node.js são escritos em JavaScript e podem ser executados no tempo de execução do Node.js no OS X, Microsoft Windows e Linux.

## Instalação
Primeiro vale testar se o Node ja não esta instalado no seu computador, para verificar isso basta abrir o Prompt de comando e digitar:

```
node -v
```
Se houver um erro voce pode instalar o Node seguindo o link a seguir:

https://nodejs.org/en/download/

*Recomenda-se instalar a versão LTs pois ela é a versão mais estável.
 ## Hello world
Para testarmos iremos utilizar o método REPL, onde, REPL significa Read Eval Print Loop e representa um ambiente de computador como um console do Windows ou shell Unix / Linux onde um comando é inserido e o sistema responde com uma saída em um modo interativo.
Sendo assim, basta abrir o prompt de comando e digitar:

```
node
```
Agora podemos escrever códigos em javascript dentro do prompt de comando. Para testarmos iremos escrever uma simples mensagem "hello World"

```
console.log('hello world')
```
Podemos ate fazer cálculos matemáticos simplesmente digitando:

```
2 + 3
```
para encerrar o node dentro do prompt de comando recomenda-se apertar "Control + C" duas vezes no teclado. Com isso temos o ambiente preparado para começar a trabalhar com node em nossa aplicação. Abaixo segue a versão em video deste tutorial: [Preparando o ambiente](https://drive.google.com/file/d/1w-FZBr9mjRjtrYJVzAtmVPzJYMSq97Wq/view)

## Simples aplicação Node.js
### Passo 1 - Módulo necessário de importação
Usamos a diretiva require para carregar o módulo http e armazenar a instância HTTP retornada em uma variável http da seguinte maneira:
```
var http = require("http");
```
### Passo 2 - Criar Servidor
Usamos a instância http criada e chamamos o método http.createServer () para criar uma instância do servidor e, em seguida, ligamos na porta 8081 usando o método listen associado à instância do servidor. Passe para ele uma função com parâmetros de solicitação e resposta. Escreva a implementação de amostra para sempre retornar "Hello World".
```
http.createServer(function (request, response) {
   response.writeHead(200, {'Content-Type': 'text/plain'});
    
   response.end('Hello World\n');
}).listen(8081);

console.log('Server running at http://127.0.0.1:8081/');
```
O código acima é suficiente para criar um servidor HTTP que escuta, ou seja, espera por uma solicitação na porta 8081 na máquina local.

### Passo 3 - Testando Request e Response

Vamos colocar os passos 1 e 2 juntos em um arquivo chamado main.js e iniciar nosso servidor HTTP como mostrado abaixo:
```
var http = require("http");

http.createServer(function (request, response) {

   response.writeHead(200, {'Content-Type': 'text/plain'});
   
   response.end('Hello World\n');
}).listen(8081);

console.log('Server running at http://127.0.0.1:8081/');
```
Agora execute o main.js para iniciar o servidor da seguinte forma:
```
node main.js
```
Verifique a saída. O servidor foi iniciado.
```
Server running at http://127.0.0.1:8081/
```
### fazendo um request ao servidor
Abra http://127.0.0.1:8081/ em qualquer navegador

# React
React é uma biblioteca JavaScript declarativa, eficiente e flexível para construir interfaces de usuário. Ele permite que você componha interfaces de usuário complexas a partir de pedaços pequenos e isolados de código chamados de “componentes”.

Para criar uma nova aplicação React usando o create-react-app, basta executar o seguinte comando:

```javascript
npx create-react-app <nome_da_aplicacao>
```
![React](https://camo.githubusercontent.com/64f18630a6e1477bcef9764b4003a9b7e8177f2e23ac5ac79d00900ecf364bbf/68747470733a2f2f692e696d6775722e636f6d2f6156687071626a2e706e67)

Esses são todos os arquivos gerados, na pasta public terá alguns arquivos padrões você pode apaga-los deixando somente o arquivo index.html. Já na pasta src você precisará somente dos arquivos App.js e index.js.

Agora podemos fazer o famoso Hello World abra o arquivo App.js que fica dentro de src (localizada na raiz da aplicação). Vamos trocar todo o conteúdo do arquivo com o seguinte código:

~~~
const App = () => {
    return(
        <h1> Hello world </h1>
    )
}

export default App:
~~~
Abra o arquivo index.js da pasta src e escreva o seguinte código.
```
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
ReactDOM.render(
  <App />,
  document.getElementById('root')
);
```

Para visualizar o que está sendo feito é preciso usar o seguinte comando:

```
npm start
```
Veja no seu navegador que a pagina já foi carregada na porta 3000, e com o live reloading do react qualquer alteração que você fizer será refletida imediatamente.

![Hello](https://res.cloudinary.com/mahenrique94/image/upload/v1549719560/hello-world-com-react_cjt2hd.png)

Agora você poderá criar componentes personalizados no React. Os componentes são peças independentes de funcionalidade que você pode reutilizar em sua aplicação, sendo os blocos de construção de todas as aplicações do React.

O arquivo App.js é um componente, mas vamos criar outro para exemplificar. Crie uma pasta components em src depois crie outra pasta com o nome de item e dentro dela crie um arquivo index.js e coloque o código a seguir.
```
const Item = ({children}) => {
    return(
      <>
        <a href="/" className="item"> {children} </a>
      </>
    )
}
export default Item;
```
O 'children' é uma forma de passarmos uma propriedade para um outro componente. Escreva o seguinte código em App.js.

```
import Item from './components/item';
 
const App = () => {
  return(
    <>
        <h1> Minha primeira aplicação em react </h1>
        <ul>
         <Item>
            Item 1
         </Item>
         <Item>
            Item 2
         </Item>
         <Item>
             Item 3
         </Item>
        </ul>
    </>
  )
}
 
export default App;
```
Veja que para usar o componente foi necessário fazer o 'import Item from './components/item';' e chamar o item '<Item> Item </Item>', veja também como foi passada a propriedade para o component 'Item', em seguida olhe as alterações no navegador.

Outra coisa importante em react são os hooks. Os Hooks nos ajudam a organizar a lógica que será usada em um componente. Podemos até criar nossos próprios Hooks para reutilizar a lógica em vários componentes.
Para criarmos um exemplos iremos criar um novo componente, então crie um componente 'Card' da mesma forma que foi feito o ultimo e dentro do arquivo coloque o seguinte código:

```
import { useState } from 'react';
const Card = () => {
    
    const [valor, setValor] = useState(0)
    
    function Adicionar (){
        setValor(valor + 1)
    }
    function Remover (){
        setValor(valor - 1)
    }
    return(
        <div className="card">
            <div>
                Meu primeiro card
            </div>
            <div>
                <button onClick={Adicionar}>Adicionar</button>
                <button onClick={Remover}>Remover</button>
                <p>{valor}</p>
            </div>
        </div>
    )
}
 
export default Card;
```
Observe como ocorre o uso do state primeiro é necessário fazer o import da função em seguida inicia-la. A minha função 'Adicionar' chama a 'setValor' do state que recebe o valor inicial e adiciona mais um.

[Tutorial Sobre react](https://drive.google.com/file/d/1ox4dGml_Pnbutj2DqLRA8j8nEkfgafWi/view?usp=sharing)

# jest

Jest é um executor de teste de JavaScript, ou seja, uma biblioteca de JavaScript para criar, executar e estruturar testes.
Configurando o projeto

Como em todo projeto JavaScript, você precisará de um ambiente NPM (certifique-se de ter o Node instalado em seu sistema). Crie uma nova pasta e inicialize o projeto com:


```javascript
mkdir getting-started-with-jest && cd $_
npm init -y
```

Em seguida, instale o Jest com:

```javascript
npm i jest --save-dev
```
Vamos também configurar um script NPM para executar nossos testes a partir da linha de comando. Abra o package.json e configure um script chamado test para executar o Jest:

```javascript
  "scripts": {
    "test": "jest"
  },
```
É hora de criar seu primeiro teste de Jest. Abra filterByTerm.spec.js e crie um bloco de teste

Exemplo de um test:

```javascript
function soma(a, b){
    return(a+b)
}

describe('Casos de teste', ()=>{
    test(('primeiro teste', ()=>{
        expect(soma(1, 2)).toBe(3)
    }))
})
```
Em um teste de Jest, você deve envolver a chamada de função dentro do expect que, juntamente com função de Jest para verificar a saída, faz os testes reais.

Para executar o teste, usar o seguinte comando:

```
npm test
```

# Como buscar dados da API Anilist (GraphQL)

GraphQL é uma linguagem de consulta para suas APIs que é fundamentalmente diferente das APIs RESTful. No GQL, fazemos uma pós-solicitação à nossa API, em vez de fazer solicitações diferentes para terminais diferentes.

Para buscar dados diferentes, podemos apenas fazer uma solicitação de postagem a um único endpoint para a API, especificando quais dados precisamos na consulta que passamos.

```
https://graphql.anilist.co
```

Como este será um tutorial muito simples, estarei apenas buscando uma pequena quantidade de dados da API, mas você pode adicionar a isso e escalar se quiser em seu projeto.



Vamos primeiro instalar o axios e instanciá-lo em nosso código. 

```
const axios = require("axios");
```

Agora vamos começar a construir nossa consulta onde especificamos quais dados e quantos dados queremos.

```
const query = `
        query ($page: Int, $perPage: Int, $search: String) {
  Page(page: $page, perPage: $perPage) {
    pageInfo {
      total
      perPage
    }
    media(search: $search, type: ANIME, sort: FAVOURITES_DESC) {
      id
      title {
        romaji
        english
        native
      }
      type
      genres
    }
  }
}
`;
```

Agora vamos decompô-lo. ```query``` é o início de nossa consulta em que temos que inicializar as variáveis que queremos usar. Por padrão, a API retorna um único objeto de resultado, portanto, se quisermos vários resultados, temos que envolver nossa consulta de ```media``` em uma consulta de ```Page```. A consulta de página também fornece o campo ```pageInfo```, que fornece informações sobre a página atual e a contagem total de resultados.

A consulta da ```media``` é onde a mágica acontece. Aqui, podemos apenas passar a variável que passamos em nossa ```consulta pai``` para obter os resultados correspondentes filtrados por aquela string de pesquisa. No exemplo mostrado aqui, estou apenas buscando o id, o título, o tipo e os gêneros dos 3 principais animes com base na avaliação dos usuários e na consulta de pesquisa (no momento da escrita), mas você pode buscar diferentes tipos de dados e aplicar vários tipos de classificação . Esse é o tipo de flexibilidade que o GraphQL oferece, tornando muito mais fácil fazer chamadas de API. Você pode verificar o guia de referência do Anilist GraphQL [aqui](https://anilist.github.io/ApiV2-GraphQL-Docs/).

Agora podemos passar os valores das variáveis que inicializamos em nossa consulta em um objeto de ```variáveis``` separado. Aqui, estou recebendo uma única página de resultado com apenas 3 itens.


```
 let variables = {
   search: query,
   page: 1,
   perPage: 3,
};
```

A parte principal do nosso código está pronta. Agora podemos combinar todos esses blocos de código com nossa chamada da api axios dentro de uma função assíncrona e estaremos CONCLUÍDOS.

```
async function getAnime(query) {
   const query = `
          query ($page: Int, $perPage: Int, $search: String) {
    Page(page: $page, perPage: $perPage) {
      pageInfo {
        total
        perPage
      }
      media(search: $search, type: ANIME, sort: FAVOURITES_DESC) {
        id
        title {
          romaji
          english
          native
        }
        type
        genres
      }
    }
  }
  `;
   
 let variables = {
   search: query,
   page: 1,
   perPage: 3,
};
   
  const headers = {
    "Content-Type": "application/json",
    Accept: "application/json",
  };
   
  const result = await axios({
    method: 'post',
    query,
    variables,
    headers
  }).catch((err) => console.log(err.message));
   
  console.log(result.data.data.Page.media); // this returns an array of the the results that corresponds to the options we passed in
  ```
É assim que os dados do resultado ficarão se eu pesquisar por “shingeki”.

```
{
  "data": {
    "Page": {
      "pageInfo": {
        "total": 57,
        "perPage": 5
      },
      "media": [
        {
          "id": 16498,
          "title": {
            "romaji": "Shingeki no Kyojin",
            "english": "Attack on Titan",
            "native": "進撃の巨人"
          },
          "type": "ANIME",
          "genres": [
            "Action",
            "Drama",
            "Fantasy",
            "Mystery"
          ]
        },
        {
          "id": 110277,
          "title": {
            "romaji": "Shingeki no Kyojin: The Final Season",
            "english": "Attack on Titan Final Season",
            "native": "進撃の巨人 The Final Season"
          },
          "type": "ANIME",
          "genres": [
            "Action",
            "Drama",
            "Fantasy",
            "Mystery"
          ]
        },
        {
          "id": 104578,
          "title": {
            "romaji": "Shingeki no Kyojin 3 Part 2",
            "english": "Attack on Titan Season 3 Part 2",
            "native": "進撃の巨人 3 Part.2"
          },
          "type": "ANIME",
          "genres": [
            "Action",
            "Drama",
            "Fantasy",
            "Mystery"
          ]
        },
        {
          "id": 30,
          "title": {
            "romaji": "Shin Seiki Evangelion",
            "english": "Neon Genesis Evangelion",
            "native": "新世紀エヴァンゲリオン"
          },
          "type": "ANIME",
          "genres": [
            "Action",
            "Drama",
            "Mecha",
            "Mystery",
            "Psychological",
            "Sci-Fi"
          ]
        },
        {
          "id": 99147,
          "title": {
            "romaji": "Shingeki no Kyojin 3",
            "english": "Attack on Titan Season 3",
            "native": "進撃の巨人 3"
          },
          "type": "ANIME",
          "genres": [
            "Action",
            "Drama",
            "Fantasy",
            "Mystery"
          ]
        }
      ]
    }
  }
}
```


# Como consumir uma API RESTful no React

Estaremos construindo um aplicativo de lista de contatos simples para exibir o nome e o e-mail do contato e, em seguida, armazenar uma frase de efeito de um contato. Faremos uso deste [endpoint](http://jsonplaceholder.typicode.com/users), ele contém um despejo JSON de dados necessários para nosso aplicativo de lista de contatos.

# Configurando o ambiente

Instalar create-react-app

Estaremos criando nosso aplicativo React usando uma ferramenta chamada create-react-app, ele vai ajudar você a configurar uma estrutura de pasta adequada e vinculação de ativos para seu aplicativo React. Execute este comando em seu terminal.

```
    npm i create-react-app
```

# Crie um novo projeto

A seguir, criaremos um novo projeto usando ```create-react-app```. Portanto, você pode alternar para o diretório de sua preferência e executar este comando em seu terminal.

```
npx create-react-app react-api
```

Isso irá gerar alguns esqueletos que você precisará para colocar o aplicativo React em execução o mais rápido possível.

Em seguida, execute o aplicativo usando o seguinte comando.

```
npm start
```

Isso abrirá automaticamente http://localhost:3000 no seu navegador e você obterá a página inicial padrão do ```create-react-app```.

# Configuração do projeto

A próxima etapa é modificar o arquivo App.js localizado na pasta src para ficar assim.

```
    // src/App.js

    import React, {Component} from 'react';

    class App extends Component {
      render () {
        return (
          // JSX to render goes here...
        );
      }
    }

    export default App;
```
 # Configurando bootstrap

Em seguida, temos que vincular o CDN do bootstrap ao arquivo ```index.html```, que pode ser encontrado na pasta public.

```
    // public/index.html
    ...
    <head>
      ...
      <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css" integrity="sha384-MCw98/SFnGE8fJT3GXwEOngsV7Zt27NXFoaoApmYm81iuXoPkFOJwJ8ERdknLPMO" crossorigin="anonymous">
      ...
    </head>
    ...
```

Quando isso for feito, renderizaremos um cartão de bootstrap no arquivo ```App.js``` incluindo este trecho no método ```return()```.

```
    // src/App.js

    import React, { Component } from 'react';

    class App extends Component {
      render() {
        return (
          <div class="card">
            <div class="card-body">
              <h5 class="card-title">Steve Jobs</h5>
              <h6 class="card-subtitle mb-2 text-muted">steve@apple.com</h6>
              <p class="card-text">Stay Hungry, Stay Foolish</p>
            </div>
          </div>
        );
      }
    }

    export default App;
```
 Se recarregarmos nosso aplicativo, as seguintes alterações refletirão a exibição do nome do contato, e-mail e frase de efeito em um cartão de bootstrap.

 # Alimentando dados dinâmicos da API

 A maioria dos aplicativos da web modernos usa o protocolo REST para se comunicarem entre si. Para isso, os dados são enviados como JSON (JavaScript Object Notation) para a API. Por sua vez, a API retorna uma carga útil JSON que pode ser dados estáticos ou dinâmicos. Nosso aplicativo analisará e exibirá os dados de maneira apresentável, tornando-os atraentes para o usuário.

 Abaixo está uma resposta JSON típica do [descarregamento](http://jsonplaceholder.typicode.com/users) da lista de contatos:

```
 [
      {
        "id": 1,
        "name": "Leanne Graham",
        "username": "Bret",
        "email": "Sincere@april.biz",
        "address": {
          "street": "Kulas Light",
          "suite": "Apt. 556",
          "city": "Gwenborough",
          "zipcode": "92998-3874",
          "geo": {
            "lat": "-37.3159",
            "lng": "81.1496"
          }
        },
        "phone": "1-770-736-8031 x56442",
        "website": "hildegard.org",
        "company": {
          "name": "Romaguera-Crona",
          "catchPhrase": "Multi-layered client-server neural-net",
          "bs": "harness real-time e-markets"
        }
      }
    ]
```

 # Criação de um estado

Um estado é simplesmente um objeto que contém dados pendentes para serem renderizados. É aqui que armazenaremos a saída da chamada de API.

```
    // src/App.js

    import React, { Component } from 'react';

    class App extends Component {

      state = {
        contacts: []
      }
      ...
    }
```

No fragmento acima, criamos um estado para armazenar a saída de nossa solicitação de API.

 # Chamando a API

Para buscar nossa lista de contatos, usaremos um método ```componentDidMount()``` em nosso arquivo ```App.js```. Este método é executado imediatamente quando nosso componente é montado e também faremos nossa solicitação de API nesse método.

```
    // src/App.js

    import React, { Component } from 'react'

    class App extends Component {
      ...
      componentDidMount() {
        fetch('http://jsonplaceholder.typicode.com/users')
        .then(res => res.json())
        .then((data) => {
          this.setState({ contacts: data })
        })
        .catch(console.log)
      }
      ...
    }
```

```fetch('http://jsonplaceholder.typicode.com/users')``` fará uma solicitação GET ao endpoint ```.then(res => res.json())``` analisa a saida para o JSON, ```.then((data) => {this.setState({ contacts: data })})``` define o valor do nosso estado para a saída da chamada de API e finalmente ```.catch (console.log)``` registra qualquer erro que obtivermos no console.

 # Criando nosso componente de contatos

Em seguida, criaremos um componente para renderizar os resultados como cartões. Para conseguir isso, criaremos um componente criando uma nova subpasta chamada ```components``` no diretório ```src```, seguida da criação de um arquivo ```contacts.js``` no diretório ```components``` executando:

```
$ mkdir src/components
$ touch src/components/contacts.js
```

O conteúdo do arquivo do componente ```contacts.js``` será o seguinte:
```
    // src/components/contacts.js

    import React from 'react'

    const Contacts = ({ contacts }) => {
      return (
        <div>
          <center><h1>Contact List</h1></center>
          {contacts.map((contact) => (
            <div class="card">
              <div class="card-body">
                <h5 class="card-title">{contact.name}</h5>
                <h6 class="card-subtitle mb-2 text-muted">{contact.email}</h6>
                <p class="card-text">{contact.company.catchPhrase}</p>
              </div>
            </div>
          ))}
        </div>
      )
    };

    export default Contacts
```

O método ```Contacts``` aceita o estado de ```contacts``` que criamos anteriormente e, em seguida, retorna uma versão mapeada do estado, que faz um loop no cartão de bootstrap para inserir o ```nome```, o ```e-mail``` e a ```frase de efeito``` do contato.

 # Renderizando o componente de contatos

A etapa final deste aplicativo é renderizar nosso componente em ```src/App.js```. Para fazer isso, temos que importar o componente para ```App.js```.

```
   // src/App.js

    import React, { Component } from 'react';
    import Contacts from './components/contacts';
    ...
```

Então, em nosso método de renderização, temos que limpar tudo o que tínhamos lá antes e passar nosso componente junto com o estado de ```contacts``` para que ele seja renderizado.

```
    // src/App.js

    import React, { Component } from 'react'
    import Contacts from './components/contacts'

    class App extends Component {
      ...
      render() {
        return (
          <Contacts contacts={this.state.contacts} />
        )
      }
    }

    export default App
```

 # Executando nosso aplicativo
Se você ainda não tem seu aplicativo em execução, pode executá-lo usando o comando ```npm start```.

![App Screenshot](https://images.ctfassets.net/1es3ne0caaid/562Cp96RBxy9hArfvoHmJ9/f3bb2f3db60b535708cd45ae878cf0b1/react-rest-api-3.png)

Isso abrirá seu navegador para que você visualize o aplicativo ou mostrará alguns erros, caso tenha esquecido alguma coisa. Você pode visitar diretamente acessando ```http://localhost:3000```. Se a porta ```3000``` já estiver disponível, você será solicitado a alterá-la.

![App Screenshot](https://images.ctfassets.net/1es3ne0caaid/7HhiEHl7512eNWwlO8lbmi/71d9f8df33ec07f19efca03103bbcbaa/react-rest-api-4.png)

Você pode conferir um vídeo desse tutorial [aqui](https://drive.google.com/file/d/1NeyaizTcScjbujbnhlWv7gEqsycl27iQ/view?usp=sharing).

