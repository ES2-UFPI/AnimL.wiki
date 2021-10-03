#  Preparando o ambiente


# React
React é uma biblioteca JavaScript declarativa, eficiente e flexível para construir interfaces de usuário. Ele permite que você componha interfaces de usuário complexas a partir de pedaços pequenos e isolados de código chamados de “componentes”.

###  Para criar uma nova aplicação React usando o create-react-app, basta executar o seguinte comando:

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

