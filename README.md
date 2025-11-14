# Mon Application Express.js

## Installation

Installez les dépendances avec npm :

```bash
npm install express
```

## Démarrage

Lancez le serveur avec :

```bash
node app.js
```

## Utilisation

L'application sera accessible sur `http://localhost:3000` par défaut.

## Structure de base

- `app.js` : Fichier principal de l'application Express.
- `package.json` : Dépendances et scripts du projet.

## Exemple de code basique

```javascript
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(port, () => {
  console.log(`Serveur démarré sur http://localhost:${port}`);
});
```