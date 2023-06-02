## Description

Notre projet est une application web de type API qui fournit des informations sur les différentes métriques couramment utilisées par DevOps pour un projet (repo) donné. Par exemple, notre application fournit différentes données sur les Issues et Pull Requests pour un projet donné.

Notre repo et projet sont documentés sur GitHub, et toutes les tâches qui y sont associées sont suivies à l’aide d’un KANBAN. L’environnement GitHub est configuré pour réduire à un minimum l’effort manuel (automatisation de processus, utilisation de templates) et pour maximiser la visibilité des éléments du projet.

L’application web que nous avons créée est conteneurisée avec Docker. Celle-ci comporte les éléments suivants:

- Base de donnée PostgreSQL (et pgadmin)
- Backend Node.js
- Gestion de package npm
- Documentation API et Frontend Swagger

Nous avons choisi ce stack en raison des connaissances préalables des membres de l'équipe et de sa simplicité de programmation, en plus de la grande quantité de documentation disponible pour chaque composante.

Notre environnement de développement est configuré et créé automatiquement à l’aide d’un Dockerfile et d’un DockerCompose.yaml

Pour accéder aux informations en rapport avec notre repo et projet GitHub, nous utilisons l’API GraphQL.

## Déploiement - build

1. Cloner le repo sur votre poste de travail

2. Pour pouvoir faire rouler l'application, il faut avoir installé Docker sur son poste de travail.

- [Installer Docker](https://docs.docker.com/engine/install/)

3. Pour lancer l'application, allez dans le dossier racine de l'app et ouvrez le terminal à cet endroit. Pour faire le build, il suffit de run:

- docker-compose up --build

4. L'application web (en utilisant Swagger) se trouve à [http://localhost:3000/docs](http://localhost:3000/docs) 

- On peut utiliser les paths utilisés dans le swagger pour faire des requetes directement


