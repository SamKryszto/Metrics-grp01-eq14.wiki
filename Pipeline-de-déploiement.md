Pour faire un déploiement automatique à Docker Hub lorsqu'on pousse un changement sur la branche main, nous utilisons CircleCI. CircleCI permet de générer des images Docker, d'exécuter du formatage, du linting et des tests unitaires, puis de déployer les images sur Docker Hub avec les bons tags. 

L'accès aux projet CircleCI peut être demandé en envoyant une requête à son administrateur.

Nous utilisons plusieurs repositoires Docker Hub pour gérer indépendamment les trois images liées au repositoire GitHub Metrics:

- samkryszto/metrics-app
- samkryszto/pgadmin
- samkryszto/postgres

Pour tirer une image de Docker Hub. Il suffit d'avoir Docker installé sur son poste de travail. Dans le CLI, pour tirer la version :latest de metrics-app, faites la commande

docker pull samkryszto/metrics-app

Vous pouvez aussi préciser le tag du build que vous voulez en particulier en ajoutant le numéro de build (ex. :32).