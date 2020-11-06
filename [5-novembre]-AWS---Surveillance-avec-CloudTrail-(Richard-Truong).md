### Surveillance avec CloudTrail

Le but qu'on veut maintenant c'est de savoir qui à accès à nos instances AWS afin de surveiller qui utilise notre application afin d'avoir un aperçu des requêtes de notre instance S3 sur AWS. C'est surtout pratique pour les utilisateurs de compte gratuit d'avoir un meilleur contrôle de leur application.

**Étapes :**
* Activer la journalisation au niveau de l'objet pour un compartiment S3 avec des événements de données AWS **CloudTrail** dans **Propriété**;
* Créer un **journal de suivi** qui pointe vers le compartiment S3 concerné avec **CloudTrail**;

**Source :** [Activer la journalisation au niveau de l'objet pour un compartiment](https://docs.aws.amazon.com/AmazonS3/latest/user-guide/enable-cloudtrail-events.html)