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

