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

Pour le but du test je voulais trouver une façon de permettre à tout le monde d'avoir accès à l'application avec la base de donnée MySQL dans AWS avec RDS. La règle **0.0/0** sur le trafic **entrant** signifie que n'importe qui de n'importe où peut se connecter via le port spécifié. Le trafic local signifie au sein du même sous-réseau. Si une destination est locale, elle ira directement à la destination.

**Source :** [Protocole IP 0.0/0](https://stackoverflow.com/questions/44234374/aws-what-does-0-0-0-0-0-and-0-mean)

### Bloquant : MySQL erreur de syntax et champ unique tors gros

**Solution :** Changer le variable "**desc**" vers "**role**" car c'est un mot réservé et changer la taille de la colonne de "**email**" de 255 à 200. (5 novembre)

**Source :** [Mots clé réservés dans MySQL](https://stackoverflow.com/questions/23446377/syntax-error-due-to-using-a-reserved-word-as-a-table-or-column-name-in-mysql#:~:text=In%20MySQL%2C%20certain%20words%20like,surround%20the%20identifier%20with%20backticks.)

**Source :** [Clé unique trop long](https://stackoverflow.com/questions/36338153/storing-email-varchar320-as-unique-1071-specified-key-was-too-long-max-ke)
