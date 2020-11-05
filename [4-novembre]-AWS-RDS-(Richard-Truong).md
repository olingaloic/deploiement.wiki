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

**Règles entrants :**

La règle **0.0/0** sur le trafic **entrant** signifie que n'importe qui de n'importe où peut se connecter via le port spécifié. Le trafic local signifie au sein du même sous-réseau. Si une destination est locale, elle ira directement à la destination.

**Source :** [Protocole IP 0.0/0](https://stackoverflow.com/questions/44234374/aws-what-does-0-0-0-0-0-and-0-mean)

### Bloquant : Aucun