### Redéploiement de l'application sur AWS [4 novembre]

Redéploiement de l'application React sur S3 ainsi que de l'application Java sur Elastic Beanstalk.

Le petit problème que l'on a eu sur ce redéploiement c'est que l'instance c'est que dans l'annotation @CrossOrigin des controllers dans l'application Spring Boot, le lien de l'instance Amazon de notre application React ne doit pas se finir par le backslash (/)

### MySQL sur AWS avec RDS (Relational Database Service) [4 novembre]

**AWS** 

1. Chercher le service RDS dans la console AWS
2. Creer la base de donnees MySQL
3. Éditer la configuration de sécurité/règles entrantes de la base de données MySQL (protocole 0.0/0)


**Spring Boot**


1. Ajouter l'import mysql-connnector dans le pom.xml
2. Créer un instance RDS de type MySQL dans AWS
3. Changer l'url du spring.datasource.url
4. Supprimer spring.datasource.driverClassName=org.h2.Driver dans application.properties
5. Regénérer le fichier jar du projet spring boot (via les commandes mvn)
6. Charger et déployer le fichier jar dans l'instance d'Elastic BeanStalk

Source : [tutoriel sur la création de base de données MySQL via RDS](https://www.youtube.com/watch?v=Tbf7F42tcBw)



### Configuration de CloudTrail + Athena [5 novembre]



Configuration de CloudTrail et Athena pour voir qui emet des requetes sur notre instance de React (S3)

**Cloudtrail**


Le but qu'on veut maintenant c'est de savoir qui à accès à nos instances AWS afin de surveiller qui utilise notre application afin d'avoir un aperçu des requêtes de notre instance S3 sur AWS. C'est surtout pratique pour les utilisateurs de compte gratuit d'avoir un meilleur contrôle de leur application.

**Étapes :**
* Activer dans le compartiment S3 les **Événements de données AWS CloudTrail** dans **Propriétés**
* Créer un **journal de suivi** qui pointe vers le compartiment S3 concerné avec **CloudTrail**
* Donner un nom au journal et sélectionner un compartiment S3 existant
* Donner un **Alias AWS KMS** (customer master key) pour le journal

**Source :** [Activer la journalisation au niveau de l'objet pour un compartiment](https://docs.aws.amazon.com/AmazonS3/latest/user-guide/enable-cloudtrail-events.html)

**Athena** 

1. Sur la console S3 copier le lien du bucket de l'application React : "s3://reactveilledeploiementaws/AWSLogs/588212429970/"
2. Sur l'editeur de requete, taper "CREATE DATABASE s3_cloudtrail_events_db" pour creer la base de donnees 
3. Puis creer la table "s3_cloudtrail_events_db.veilledeploiement_table" ou on va stocker les requetes qui ont ete emises sur l'instance
4. Cliquer sur Options et changer la localisation des resultats de requete pour notre bucket : "s3://reactveilledeploiementaws/AWSLogs/588212429970/" 
5. Creer la table s3_cloudtrail_events_db.veilledeploiement_table en changeant la location a notre bucket (LOCATION 's3://reactveilledeploiementaws/AWSLogs/588212429970/';)

Pour faire des recherches sur la table, on peut entrer la requete suivante par exemple : 
SELECT * FROM s3_cloudtrail_events_db.veilledeploiement_table
WHERE eventsource='s3.amazonaws.com'
LIMIT 10;

**Source :** [Configuration d'Athena AWS](https://docs.aws.amazon.com/AmazonS3/latest/dev/cloudtrail-request-identification.html#cloudtrail-logging-s3-requests)