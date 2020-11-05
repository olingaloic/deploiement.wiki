### Spring boot + MySQL sur AWS avec RDS ()

Amazon Relational Database Service (RDS) 

**Étapes :**
* Taper RDS dans la console de AWS;
* Créer une base de données MySQL dans AWS;
* Éditer la configuration de sécurité (**Règles entrantes**) de la base de données MySQL;
* Ajouter l'import **mysql-connnector** dans le pom.xml;
* Créer un instance RDS de type MySQL dans AWS;
* Changer l'url du **spring.datasource.url=jdbc:h2:mem:testdb**
* Supprimer **spring.datasource.driverClassName=org.h2.Driver** dans application.properties;
* Regénérer le fichier jar du projet spring boot;
* Charger et déployer le fichier jar dans l'instance d'Elastic BeanStalk;

**Source :** [AWS - RDS](https://aws.amazon.com/fr/rds/)¸

### Bloquant : Aucun