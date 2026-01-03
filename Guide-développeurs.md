Ce document est destiné aux développeurs amenés à maintenir ou faire évoluer le projet Cyberpunk CLI.
Il décrit l’architecture du projet, l’organisation du code et les pistes d’évolution à moyen terme.

**Architecture générale**

Le projet est organisé autour de :

une interface CLI interactive

des actions modulaires

une séparation claire entre logique métier, I/O et interface utilisateur

Structure du projet
gl02_cyberpunk/
├── src/
│   ├── app.js              # Point d’entrée CLI (Caporal)
│   ├── menu.js             # Menu interactif principal
│   ├── Examen.js           # Modèle Examen
│   ├── Question.js         # Modèle Question
│   ├── User.js             # Modèle Utilisateur
│   ├── gift_parser.js      # Parser GIFT
│   ├── writeGift.js        # Export GIFT
│   ├── action/
│   │   ├── Action.js              # Classe de base CLI
│   │   ├── MenuAction.js          # Classe de base des menus
│   │   ├── index.js               # Auto-découverte des actions
│   │   ├── *.menu.action.js       # Actions du menu
│   └── service/
│       ├── io_service.js           # Service IO générique
│       └── gift_io_service.js      # IO spécifique GIFT
├── data/                            # Fichiers GIFT de test
├── test/specs/                      # Tests unitaires
└── README.md

**Fonctionnement des actions**

Les actions CLI héritent de Action

Les actions du menu héritent de MenuAction

Les fichiers *.menu.action.js sont auto-découverts via action/index.js

**Chaque action définit :**

un id

un label

une méthode execute(...)

Parser GIFT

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

Lancer les tests
npm test

Couverture de code
npm run coverage

Organisation des tests
test/specs/
├── Examen_spec.js
├── Question_spec.js
├── User_spec.js
├── gift_parser.spec.js
├── writeGift_spec.js
├── vcard_menu_action_spec.js
└── services/

**Pistes d’évolution à moyen terme**

support avancé des questions numériques et ouvertes
possibilité de charger un examen pour ajouter/supprimer des questions
possibilité de se connecter à son profil à l'aide d'une authentification
amélioration de la gestion des erreurs et des messages utilisateur

Plan de test

Le plan de test et les résultats sont disponibles dans la page Plan de Test et Cahier de Recette