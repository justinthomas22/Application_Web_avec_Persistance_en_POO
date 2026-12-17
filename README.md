# Application Web avec Persistance en POO

Application web de gestion scolaire développée en PHP dans le cadre du module R3.01 du BUT Informatique.

Le projet met en pratique la programmation orientée objet, la persistance des données et l'architecture MVC à travers la gestion des différentes ressources d'un établissement scolaire.

**[Voir la vidéo de démonstration](Utilisation_site%281%29.mp4)**

## Fonctionnalités

- Authentification et gestion des sessions utilisateurs.
- Gestion des étudiants et des enseignants.
- Gestion des modules et des matières.
- Gestion des cours et de leurs horaires.
- Ajout, consultation, modification et suppression des données (CRUD).
- Recherche et filtrage des enregistrements.
- Validation des données saisies.
- Persistance des informations dans une base de données MySQL.

## Architecture du projet

L'application repose sur une architecture de type MVC (Modèle-Vue-Contrôleur).

```mermaid
flowchart TD
    A[Utilisateur] --> B[index.php]
    B --> C[Contrôleurs PHP]
    C --> D[Classes métier]
    D --> E[PDO]
    E --> F[(MySQL)]
    C --> G[Vues PHP et HTML]
    G --> A
```

### Arborescence

```text
Application_Web_avec_Persistance_en_POO/
├── TD3/
│   ├── class/              # Classes métier et authentification
│   ├── conf/               # Configuration
│   ├── controllers/        # Contrôleurs principaux
│   ├── cours/              # Gestion des cours
│   ├── enseignants/        # Gestion des enseignants
│   ├── etudiants/          # Gestion des étudiants
│   ├── matieres/           # Gestion des matières
│   ├── modules/            # Gestion des modules
│   ├── css/                # Feuilles de style
│   ├── img/                # Ressources graphiques
│   ├── js/                 # Scripts JavaScript
│   ├── inc/                # Composants communs des pages
│   ├── lib/                # Connexion PDO et fonctions utilitaires
│   ├── views/              # Vues principales
│   ├── docs/               # Documentation PHP générée
│   ├── check_login.php     # Traitement de l'authentification
│   ├── login.php           # Page de connexion
│   ├── delog.php           # Déconnexion
│   ├── index.php           # Point d'entrée
│   ├── composer.json       # Dépendances PHP
│   └── phpdoc.xml          # Configuration de phpDocumentor
├── r301project.sql         # Structure et données de la base
└── README.md
```

Chaque espace de gestion possède ses propres contrôleurs et vues pour organiser les opérations CRUD.

### Modèle de données

```mermaid
erDiagram
    MP_USERS ||--o| MP_ETUDIANTS : associe
    MP_USERS ||--o| MP_ENSEIGNANTS : associe
    MP_MODULES ||--o{ MP_MATIERES : contient
    MP_MATIERES ||--o{ MP_COURS : concerne
    MP_ENSEIGNANTS ||--o{ MP_COURS : dispense
```

Les classes PHP représentent les différentes entités métier et assurent leur persistance grâce à PDO.

## Stack technique

| Technologie | Version | Utilisation |
| --- | --- | --- |
| PHP | 8.x recommandé | Back-end et programmation orientée objet |
| MySQL | Export réalisé sous 9.1 | Base de données relationnelle |
| PDO | — | Accès à la base de données |
| HTML5 | — | Structure des interfaces |
| CSS3 | — | Mise en page et design |
| JavaScript | — | Interactions utilisateur |
| W3.CSS | 4 | Composants d'interface |
| Font Awesome | 6.2.1 | Icônes |
| Composer | — | Gestion des dépendances |
| PHP dotenv | 5.6.1 | Configuration de l'environnement |
| phpDocumentor | 3 | Documentation technique |
| Git / GitHub | — | Gestion de versions |

## Temps consacré au projet

| Indicateur | Valeur |
| --- | --- |
| Première publication | 3 novembre 2025 |
| Dernière modification analysée | 5 novembre 2025 |
| Période d'activité observable | 2 jours |
| Nombre de commits à cette date | 2 |
| Contexte | Projet universitaire |

Ces informations proviennent de l'historique Git. Le temps de développement réalisé avant la publication du dépôt reste à renseigner.

## Prérequis

- [PHP](https://www.php.net/downloads)
- [MySQL Community Server](https://dev.mysql.com/downloads/mysql/)
- [Composer](https://getcomposer.org/download/)
- [Git](https://git-scm.com/downloads)

Les extensions PHP `PDO` et `pdo_mysql` doivent également être activées.

Il est possible d'utiliser un environnement de développement local comme [WampServer](https://www.wampserver.com/) pour disposer de PHP et MySQL.

## Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/justinthomas22/Application_Web_avec_Persistance_en_POO.git
cd Application_Web_avec_Persistance_en_POO
```

### 2. Installer les dépendances

```bash
cd TD3
composer install
cd ..
```

### 3. Créer la base de données

Démarrer MySQL, puis ouvrir le client SQL.

```bash
mysql -u root -p
```

Créer une nouvelle base de données et importer le fichier fourni.

```sql
CREATE DATABASE r301project CHARACTER SET utf8mb4;

USE r301project;

SOURCE r301project.sql;
```

L'importation doit être réalisée dans une base dédiée au projet, car le fichier SQL contient des instructions de suppression et de recréation de tables.

### 4. Configurer la connexion

Configurer le fichier `TD3/.env` avec les paramètres de l'environnement local.

```dotenv
DB_HOST=localhost
DB_NAME=r301project
DB_PORT=3306
DB_USER=mon_utilisateur
DB_PASS=mon_mot_de_passe
```

Certains contrôleurs utilisent directement des paramètres de connexion PDO dans leur code. Adapter également ces connexions pour qu'elles correspondent à la configuration MySQL locale.

## Lancement du projet

Depuis la racine du dépôt, démarrer le serveur PHP.

```bash
php -S localhost:8000
```

L'application est accessible à l'adresse :

http://localhost:8000/TD3/

Il est également possible de lancer le projet depuis un serveur Apache local, tel que celui fourni par WampServer.

## Tests

Les vérifications reposent principalement sur des tests fonctionnels manuels.

### Vérification de la syntaxe PHP

```bash
php -l TD3/index.php
php -l TD3/class/etudiant.class.php
php -l TD3/class/enseignant.class.php
```

### Scénarios de tests

| Fonctionnalité | Résultat attendu |
| --- | --- |
| Connexion | Accès à l'application avec un compte de test valide |
| Ajout d'un étudiant | Enregistrement dans la base |
| Modification d'un enseignant | Mise à jour des informations |
| Création d'un module | Apparition dans la liste des modules |
| Ajout d'une matière | Association à un module existant |
| Création d'un cours | Association à une matière et à un enseignant |
| Recherche | Affichage des résultats correspondant aux critères |
| Suppression | Suppression de l'enregistrement concerné |
| Déconnexion | Fermeture de la session utilisateur |

L'authentification actuelle utilise MD5, alors que certaines classes utilisent `password_hash()` pour créer les comptes. L'unification de ces mécanismes reste nécessaire pour garantir la compatibilité des nouveaux comptes.

## Pipeline de traitement des données

```mermaid
flowchart TD
    A[Saisie utilisateur] --> B[Formulaire HTML]
    B --> C[Contrôleur PHP]
    C --> D[Hydratation de l'objet métier]
    D --> E[Validation des données]
    E --> F[Requête préparée PDO]
    F --> G[Base de données MySQL]
    G --> H[Affichage du résultat]
```

Les objets métier centralisent les opérations de création, de lecture, de modification et de suppression des données.

## Concepts techniques abordés

- Programmation orientée objet.
- Encapsulation et hydratation des objets.
- Architecture MVC.
- Persistance des données.
- Requêtes préparées avec PDO.
- Opérations CRUD.
- Gestion des sessions PHP.
- Relations entre tables.
- Validation des formulaires.
- Gestion des dépendances avec Composer.

## Documentation technique

La documentation des classes et des méthodes est disponible dans :

[TD3/docs/index.html](TD3/docs/index.html)

Elle a été générée avec phpDocumentor à partir du code source de l'application.

## Participant au projet

| Participant | Contribution |
| --- | --- |
| [Thomas Justin](https://github.com/justinthomas22) | Développement de l'application et intégration de la persistance des données |
