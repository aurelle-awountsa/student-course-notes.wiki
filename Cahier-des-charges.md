# Cahier des charges
## 1. Introduction
### 1.1 Contexte

Dans le but de simplifier la gestion de notes de différents cours et d’optimiser la révision les étudiants, cette application web vise à offrir un outil organisationnelperformant qui permettra la saisie et l’organisation de notes de cours, l’ajout de photos et documents, la réalisation de sondages sur le niveau de compréhension de la matière, ainsi qu’un système de rappels personnalisés en fonction des difficultés identifiées.

### 1.2 Objectifs 
*  Organisation des contenus pédagogiques : Permettre aux étudiants de stocker et de consulter des notes, images et documents, organisés par zones thématiques.
* Évaluation de la compréhension : Intégrer un système d'évaluation permettant à l’étudiant d’auto-évaluer sa compréhension d’une matière.
* Système de rappels: Mettre en place des notifications pour rappeler aux étudiants de réviser les contenus en fonction de leur niveau de difficulté de compréhension.
* Sécurité et personnalisation : Assurer la sécurité des données et proposer une expérience utilisateur personnalisée.

## 2. Présentation général du projet
### 2.1 Public cible
L'application est à usage d'étudiants de tous niveaux souhaitant organiser et leurs notes de cours.
### 2.2 Environnement technique
* Frontend: L'application web sera responsive avec comme technologie en frontend **Angular.js** et du css pour le style
* Backend: Serveur web; Nous utiliserons pour le dévéloppement de ce projet le serveur **Node.js** pour la gestion de l'authentification, la gestion des contenues ainsi que la planification des rappels.</br>
* Base de données: Afin de stocker les données liées à l'application, nous utiliserons comme base de données **MongoDB**
* Infrastructure d'hébergement: Afin de pouvoir héberger notre site web, nous utiliserons comme serveur d'hébergement AWS.

## 3. Demande fonctionnelle
### 3.1 Gestion des utilisateurs
* Inscription et authentification
> Un formulaire d’inscription avec validation des données (email, mot de passe, informations de base).

> Système de connexion sécurisé (possibilité d’intégrer l’authentification via réseaux sociaux ou SSO universitaire).

* Profils utilisateur gestion des informations personnelles
### 3.2 Organisation et gestion des zones
* Defiinition des zones: Possibilité de créer et personnalisé les zones et de les prédéfinir par matière et par année
* Navigation: Il est intérrressant de mettre en place une interface intuitive pour naviguer entre les différentes zones ainsi qu'un système de recherche et de filtres par mots-clés, tags, dates.
### 3.3 Gestion des contenus
* Notes de cours: éditeur de texte riche pour la saisie de notes.
* Ajout de médias: fonctionnalité d’upload et de gestion des images, photos et documents complémentaires 
* Organisation et classement: association des contenus à des zones spécifiques et système de tags et catégories pour faciliter le classement et la recherche.
### 3.4 Sondage sur le Niveau de Compréhension
* Interface de sondage :
> Formulaire simple et ergonomique où l’étudiant évalue sa compréhension (par exemple, via une échelle de 1 à 5, étoiles.

> Possibilité d’ajouter des commentaires complémentaires ou des précisions sur les difficultés rencontrées.

* Enregistrement et suivi :
Stockage des réponses associées au profil, à la matière/zone et à la date et visualisation de l’historique des sondages via un tableau de bord.
