### Spring boot + MySQL sur AWS avec RDS (Relational Database Service)

Amazon Relational Database Service (RDS) 

**Étapes aws :**
* Taper RDS dans la console de AWS;
* Créer une base de données MySQL dans AWS;
* Éditer la configuration de sécurité (**Règles entrantes**) de la base de données MySQL;

Tester avec Postman et l'application localement sur ma machine.

**Étapes spring boot :**
* Ajouter l'import **mysql-connnector** dans le pom.xml;
* Créer un instance RDS de type MySQL dans AWS;
* Changer l'url du **spring.datasource.url=jdbc:h2:mem:testdb**
* Supprimer **spring.datasource.driverClassName=org.h2.Driver** dans application.properties;
* Regénérer le fichier jar du projet spring boot;
* Charger et déployer le fichier jar dans l'instance d'Elastic BeanStalk;

Tester avec Elastic BeanStalk et AWS S3.

**Source :** [AWS - RDS](https://aws.amazon.com/fr/rds/)¸

**Règles entrants :**

La règle **0.0/0** sur le trafic **entrant** signifie que n'importe qui de n'importe où peut se connecter via le port spécifié. Le trafic local signifie au sein du même sous-réseau. Si une destination est locale, elle ira directement à la destination.

**Source :** [Protocole IP 0.0/0](https://stackoverflow.com/questions/44234374/aws-what-does-0-0-0-0-0-and-0-mean)

### Bloquant : MySQL erreur de syntax - mots réservé et champ unique tors gros

**Solution :** Changer le variable "**desc**" vers "**role**" et changer la taille de la colonne de "**email**" de 255 à 200.