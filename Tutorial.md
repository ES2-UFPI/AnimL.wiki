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

