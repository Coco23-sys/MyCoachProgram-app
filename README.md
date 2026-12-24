# CoachProgram

## Présentation

CoachProgram est une application web dédiée à la programmation sportive.
Elle a pour objectif de permettre aux utilisateurs de planifier leurs séances,
organiser leurs entraînements et suivre leur progression.

Le projet est actuellement en cours de développement.

## Technologies

- HTML5
- CSS3
- Git et GitHub
- Docker
- Docker Compose
- Nginx
- PostgreSQL 16 (configuration prévue)

## Prérequis

Avant de lancer le projet, vous devez disposer de :

- Visual Code Studio
- Git
- Docker
- Docker Compose

## Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/Coco23-sys/MyCoachProgram-app.git
```

### 2. Accéder au projet

```bash
cd MyCoachProgram-app
```

### 3. Configurer les variables d'environnement

Si le projet utilise PostgreSQL, copier le fichier modèle :

```bash
cp .env.example .env
```

Modifier ensuite le fichier `.env` avec les paramètres adaptés à votre environnement.

### 4. Lancer les conteneurs Docker

```bash
docker compose up -d
```

### 5. Accéder à l'application

Ouvrir votre navigateur à l'adresse :

http://localhost:8080

Le serveur web Nginx sert la page d'accueil depuis le dossier local `public`,
monté dans le conteneur via un bind mount.

## Arrêter le projet

Pour arrêter les conteneurs :

```bash
docker compose down
```

Les données PostgreSQL sont conservées dans le volume Docker nommé,
sauf suppression explicite de celui-ci.

## Organisation Git

- `main` : branche principale stable
- `dev` : branche d'intégration et de validation
- `feature/*` : branches dédiées au développement des fonctionnalités

Les fonctionnalités sont développées sur des branches dédiées,
puis intégrées dans `dev` avant validation sur `main`.

## Gestion de projet

- Trello : [Lien vers le tableau Trello](https://trello.com/b/g2tBguhY/coachprogram-suivi-agile)
- Figma : [Lien vers la maquette Figma](https://www.figma.com/design/83a4L2Ebf4jaoIvbyAflWx/CoachingProgram?node-id=10-51&t=zEJj9aIlUWwK4ZU3-1)

## Sécurité

- Le fichier `.env` contenant les variables sensibles ne doit pas être versionné.
- Le fichier `.env.example` sert de modèle de configuration.
- Les fichiers sensibles sont exclus du suivi Git via `.gitignore`.

## Licence

Projet réalisé dans le cadre d'une formation Développeur Web et Web Mobile à Epie Formation.