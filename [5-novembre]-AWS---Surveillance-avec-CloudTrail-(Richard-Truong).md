### Surveillance avec CloudTrail

Le but qu'on veut maintenant c'est de savoir qui à accès à nos instances AWS afin de surveiller qui utilise notre application afin d'avoir un aperçu des requêtes de notre instance S3 sur AWS. C'est surtout pratique pour les utilisateurs de compte gratuit d'avoir un meilleur contrôle de leur application.

**Étapes :**
* Activer dans le compartiment S3 les **Événements de données AWS CloudTrail** dans **Propriétés**;
* Créer un **journal de suivi** qui pointe vers le compartiment S3 concerné avec **CloudTrail**;
* Donner un nom au journal et sélectionner un compartiment S3 existant;
* Donner un **Alias AWS KMS** (customer master key) pour le journal;

**Source :** [Activer la journalisation au niveau de l'objet pour un compartiment](https://docs.aws.amazon.com/AmazonS3/latest/user-guide/enable-cloudtrail-events.html)