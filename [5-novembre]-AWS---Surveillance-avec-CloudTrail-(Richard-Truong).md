### Surveillance avec CloudTrail

Le but qu'on veut maintenant c'est de savoir qui à accès à nos instances AWS afin de surveiller qui utilise notre application afin d'avoir un aperçu des requêtes de notre instance S3 sur AWS. C'est surtout pratique pour les utilisateurs de compte gratuit d'avoir un meilleur contrôle de leur application.

**Étapes :**
* Activer dans le compartiment S3 les **Événements de données AWS CloudTrail** dans **Propriétés**;
* Créer un **journal de suivi** qui pointe vers le compartiment S3 concerné avec **CloudTrail**;
* Donner un nom au journal et sélectionner un compartiment S3 existant;
* Donner un **Alias AWS KMS** (customer master key) pour le journal;

**Source :** [Activer la journalisation au niveau de l'objet pour un compartiment](https://docs.aws.amazon.com/AmazonS3/latest/user-guide/enable-cloudtrail-events.html)

### Configuration de CloudTrail + Athena [5 novembre]

Après avoir configurer le CloudTrail, il faut pouvoir organiser et analyser nos informations. Amazon Athena est un service de requête interactif qui facilite l'analyse des données dans Amazon S3 à l'aide de SQL standard et Athena est sans serveur, il n'y a donc pas d'infrastructure à gérer.

**Étapes :**
* Sur la console S3 copier le lien du bucket de l'application React : "s3://reactveilledeploiementaws/AWSLogs/588212429970/"
* Sur l'editeur de requete, taper "CREATE DATABASE s3_cloudtrail_events_db" pour creer la base de donnees 
* Puis creer la table "s3_cloudtrail_events_db.veilledeploiement_table" ou on va stocker les requetes qui ont ete emises sur l'instance
* Cliquer sur Options et changer la localisation des resultats de requete pour notre bucket : "s3://reactveilledeploiementaws/AWSLogs/588212429970/" 
* Creer la table s3_cloudtrail_events_db.veilledeploiement_table en changeant la location a notre bucket (LOCATION 's3://reactveilledeploiementaws/AWSLogs/588212429970/';)

Pour faire des recherches sur la table, on peut entrer la requete suivante par exemple : 
SELECT * FROM s3_cloudtrail_events_db.veilledeploiement_table
WHERE eventsource='s3.amazonaws.com'
LIMIT 10;

**Source :** [CloudTrail requêtes avec Athena](https://docs.aws.amazon.com/AmazonS3/latest/dev/cloudtrail-request-identification.html#cloudtrail-logging-s3-requests)