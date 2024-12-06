# Guia d'Instal·lació

Aquesta guia t'ajudarà a instal·lar i configurar el projecte.

## Requisits

Assegura't de tenir instal·lats els següents programes:

- Node.js
- npm

## Passos d'Instal·lació

Segueix aquests passos per instal·lar el projecte:

1. Clona el repositori:
    ```sh
    git clone https://github.com/usuari/projecte.git
    cd projecte
    ```

2. Instal·la les dependències:
    ```sh
    npm install
    ```

3. Executa l'aplicació:
    ```sh
    npm start
    ```

## Exemple de Codi

Aquí tens un exemple de codi en JavaScript per inicialitzar l'aplicació:

```javascript
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
  res.send('Hola, món!');
});

app.listen(port, () => {
  console.log(`L'aplicació està escoltant a http://localhost:${port}`);
});
