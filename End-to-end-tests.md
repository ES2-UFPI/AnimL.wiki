# End-to-end tests
 Nossos test foram desenvolvidos com o cypress, ele é uma ferramenta de teste de front-end desenvolvida para a web moderna. 

 Configurando testes Não há servidores, drivers ou quaisquer outras dependências para instalar ou configurar.

#  Setting up tests
## Install Cypress via yarn:

```bash
  yarn init
  yarn add -D cypress
  yarn cypress open
```

## Running Tests

```bash
   yarn cypress run
  --headed
  --browser firefox
```

## Escrevendo primeiro teste.

Cada bloco de it vai ter apenas uma asserção, para ter certeza de que
depois das ações que foram realizadas a aplicação se encontra no estado
esperado.

```javascript
describe("Home Page", () => {
     context("when adding a product to the cart", () => {
       it("opens the cart", () => {
        // ...
       });
       it("includes the product in the cart", () => {
          // ...
       });
    });
});
```
## Exemplo de test feito na aplicação.
### Testando se o conteúdo da home.

![exemplo](https://media.discordapp.net/attachments/890208674704941070/913137678688591892/code.png?width=535&height=427)

### Testando conteédo da página de favoritos.

![exemplo2](https://cdn.discordapp.com/attachments/890208674704941070/913140421771804722/code.png)
