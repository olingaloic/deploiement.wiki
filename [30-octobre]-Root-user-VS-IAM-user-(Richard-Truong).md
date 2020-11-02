### Différence entre Root User VS IAM User

**ROOT :**
Par défaut, le Root User créer à partir de notre courriel id et notre mot de passe. Le Root user à un accès complet de notre compte et notre application ce qui le permet de même fermer notre compte AWS. 

**IAM (Identity and Access Management) :** 
Il est fortement recommandé d'utilisé un IAM user pour nos activités même pour les administrateurs par convention et bonne pratique il faut créer des identifiants de group IAM user.

Il faut aller dans la **Console** de AWS par la suite **Services** et de taper **IAM** ce qui va nous permettre de créer des usagers AWS, les assignés à des groupes et les assignés des permissions.

AWS va générer automatiquement un lien unique pour se connecter en tant que IAM user au lieu de Root user.

Création des IAM users **oinlgamedjoloic_dev** et **truongrichard_dev** et assigné dans le groupe **devteam**. 

**Source :** [Documentation AWS - ROOT vs IAM](https://docs.aws.amazon.com/general/latest/gr/root-vs-iam.html)
### Bloquant : aucun