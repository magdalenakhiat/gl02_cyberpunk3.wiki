Ce document est destiné aux développeurs amenés à maintenir ou faire évoluer le projet Cyberpunk CLI.
Il décrit l’architecture du projet, l’organisation du code et les pistes d’évolution à moyen terme.

**Architecture générale**

Le projet est organisé autour de :

-une interface CLI interactive

-des actions modulaires

-une séparation claire entre logique métier, I/O et interface utilisateur

**Structure du projet**
```text
gl02_cyberpunk/
├── src/
│   ├── app.js
│   ├── menu.js
│   ├── Examen.js
│   ├── Question.js
│   ├── User.js
│   ├── gift_parser.js
│   ├── writeGift.js
│   ├── action/
│   │   ├── Action.js
│   │   ├── MenuAction.js
│   │   ├── index.js
│   │   ├── examen.menu.action.js
│   │   ├── visualiser.menu.action.js
│   │   ├── profil.menu.action.js
│   │   ├── vcard.menu.action.js
│   │   ├── simuler.menu.action.js
│   │   └── quitter.menu.action.js
│   └── service/
│       ├── io_service.js
│       └── gift_io_service.js
├── data/
├── test/specs/
├── package.json
└── README.md
```
**Fonctionnement des actions**

Les actions CLI héritent de Action

Les actions du menu héritent de MenuAction

Les fichiers *.menu.action.js sont auto-découverts via action/index.js

**Chaque action définit :**

un id

un label

une méthode execute(...)

**Parser GIFT**

Le fichier gift_parser.js :

lit le contenu texte d’un fichier GIFT

extrait les catégories

transforme les blocs en objets Question

remplit les champs :

enonce

type

reponses

reponsesCorrectes

**Tests**

Les tests unitaires sont basés sur Jasmine.

-Lancer les tests

npm test

- Couverture de code

npm run coverage

-Organisation des tests


**Pistes d’évolution à moyen terme**

support avancé des questions numériques et ouvertes
possibilité de charger un examen pour ajouter/supprimer des questions
possibilité de se connecter à son profil à l'aide d'une authentification
amélioration de la gestion des erreurs et des messages utilisateur

**Plan de test**

Le plan de test et les résultats sont disponibles dans la page Plan de Test et Cahier de Recette