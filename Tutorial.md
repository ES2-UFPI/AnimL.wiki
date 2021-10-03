#  Preparando o ambiente
- [sla](https://github.com/gabrielscn)



# React
React é uma biblioteca JavaScript declarativa, eficiente e flexível para construir interfaces de usuário. Ele permite que você componha interfaces de usuário complexas a partir de pedaços pequenos e isolados de código chamados de “componentes”.

###  Para criar uma nova aplicação React usando o create-react-app, basta executar o seguinte comando:

```javascript
npx create-react-app <nome_da_aplicacao>
```
![React](https://camo.githubusercontent.com/64f18630a6e1477bcef9764b4003a9b7e8177f2e23ac5ac79d00900ecf364bbf/68747470733a2f2f692e696d6775722e636f6d2f6156687071626a2e706e67)

Esses são todos os arquivos gerados, na pasta public terá alguns arquivos padrões você pode apaga-los deixando somente o arquivo index.html. Já na pasta src você precisará somente dos arquivos App.js e index.js.

Agora podemos fazer o famoso Hello World abra o arquivo App.js que fica dentro de src (localizada na raiz da aplicação). Vamos trocar todo o conteúdo do arquivo com o seguinte código:

```
const App = () => {
    return(
        <h1> Hello world </h1>
    )
}

export default App:
```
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
