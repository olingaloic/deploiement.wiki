### Creation de compte AWS rapide et gratuit [29 octobre] 

[Lien pour ouvrir le compte AWS](https://aws.amazon.com/fr/)

### Root vs IAM [30 octobre]

Le user root a un accès total aux ressources. Il est le seul a pouvoir fermer un compte IAM.

Le seul moyen de limiter les permissions du user root est d'utiliser le SCP (Service Control Policy).
Il est toutefois recommandé d'utiliser l'IAM : Identity and Access Management pour éviter de faire cela. Ce dernier est également capable d'avoir un accès complet mais seulement si on l'autorise a les avoir.

Les IAM users _olingamedjoloic_dev_ (Loic) et _truongrichard_dev_ (Richard) sont assignés au groupe devteam.

Source : [documentation AWS](https://docs.aws.amazon.com/general/latest/gr/root-vs-iam.html)

### AWS Elastic Beanstalk [31 octobre]

AWS Elastic Beanstalk est un service que l'on utilise pour déployer et mettre à l'échelle des applications et services Web développés en Java, .NET, PHP, Node.js, Python, Ruby, Go et Docker sur des serveurs comme Apache, Nginx, Passenger et IIS. Ce que l'on s’apprête a déployer est notre application de Projet Intégré, une application utilisant Spring Boot (Java) et React. Elle tourne sur un serveur Tomcat.  

Créer une instance AWS Elastic Beanstalk selon la région présente deux avantages. Le premier est de pouvoir indiquer la région du monde dans laquelle on se trouve afin de profiter du serveur se situant dans celle-ci ainsi que de sa connexion. Le second avantage est que cela permet d'avoir une sauvegarde lorsque le serveur tombe en panne.

C'est ici que l'on televerse le jar java et que l'on déploie. C'est ici que l'on voit si l'environnement est en santé, que l'on peut le reconstruire ou l’arrêter.  

Source : [documentation AWS](https://aws.amazon.com/fr/elasticbeanstalk/)

### Deploiement du backend [31 octobre]

1. Il s'agissait de generer un fichier .jar de notre application de Projet Integre 
2. Ensuite, charger et le deployer sur AWS Elastic Beanstalk

### Deploiement du frontend [31 octobre]

1. Changer le port de l'application React du port 3000 au port 5000
2. Deployer sur AWS S3 (npm build)
   
    * Ajouter l'annotation CrossOrigin au dessus des controlleurs du backend en mettant l'url du front end (application React) et redeployer le backend
    * Il faut aller dans S3 dans Services
    * Créer un compartiment (Bucket)
    * Décocher "Bloquer tous les accès publics"
    * Dans le terminal de notre application react, taper npm run build
    * Charger les fichiers générer dans le compartiment (Bucket)
    * Sélectionner l'hébergement de site Web statique dans Propriétés, entrez index.html pour le document d'index











 
