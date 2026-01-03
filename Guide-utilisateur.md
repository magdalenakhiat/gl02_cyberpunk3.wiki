Cyberpunk CLI est un outil en ligne de commande permettant de créer, analyser et manipuler des examens au format GIFT.
Il s’adresse principalement aux enseignants ou aux utilisateurs souhaitant gérer des banques de questions.

**Installer les dépendances**
npm install

**Lancer l’application**
npm start

L’application démarre alors en mode menu interactif.

**Menu principal**
========================================
        CYBERPUNK CLI - Menu Principal
========================================
1. Créer un examen GIFT
2. Visualiser une question
3. Générer un profil d'examen
4. Générer ma fiche de contact (vCard)
5. Simuler un examen
6. Quitter
========================================

Description des fonctionnalités
1. Créer un examen GIFT
Cette fonctionnalité permet de créer un examen de manière interactive 👍 
-saisie de l’énoncé, du type et des réponses pour chaque question
-vérification de la conformité (15 à 20 questions, absence de doublons)
-export de l’examen au format GIFT

2. Visualiser une question
Permet de charger un fichier GIFT existant et d’afficher une question précise :
-affichage du nombre total de questions détectées
-sélection d’une question par son identifiant (1 à N)
-affichage du type, de l’énoncé, des réponses et des réponses correctes

3. Générer un profil d’exame
Analyse un examen GIFT et produit un profil statistique :
-nombre total de questions
-répartition par type de question (pourcentages)
-catégories présentes
-vérification de la conformité de l’examen

4. Générer une fiche de contact (vCard)
Génère une fiche de contact au format vCard 3.0 (RFC 2426) :
-champs obligatoires : nom, prénom, email
-champs optionnels : téléphone, organisation
-validation des données saisies
-export au format .vcf

5. Simuler un examen : 
Permet de simuler un examen à partir d’un fichier GIFT existant :
- chargement d’un fichier GIFT
- affichage des questions une par une
- saisie des réponses par l’utilisateur
- correction immédiate
- calcul d’un score final

5. Quitter :
Ferme l’application.

**Types de questions supportés**

choix_multiple : QCM
vrai_faux : questions vrai/faux
correspondance : appariement
mot_manquant : texte à trous (short answer)

**Exemple d’utilisation**
npm start
→ Choisir 2 (Visualiser une question)
→ Entrer : data/U3-p30-Reading.gift
→ Entrer l’ID : 1