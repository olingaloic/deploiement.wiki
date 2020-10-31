### AWS Elastic Beanstalk

Sélectionner une région où créer votre instance d'Elastic BeanStalk. Les avantages des régions c'est que ça permet d'avoir de meilleur connexion selon les régions et aussi d'avoir un sauvegarde dans le cas où le serveur d'une région en particulier tombe en panne.

Créer un environnement vide afin de déposer notre application

Le statut de nôtre environnement devrait être vert en « **Santé** »

Nous avons aussi l'option au milieu de « **chargé et déployer** » notre fichier jar de notre application java.

Dans le menu dropdown action nous avons les options suivants : 
* Redémarrer le serveur
* Reconstruire l'environnement
* Arrêter l'environnement

**ATTENTION :** Il faut arrêter l'environnement lorsqu'on ne l'utilise plus, sinon si on dépasse l'utilisation gratuit, nous allons être chargé de l'argent!

**Source :** https://aws.amazon.com/fr/elasticbeanstalk/

EC2 (Elastic Compute Cloud 2) : Web service afin d'obtenir des ressources virtuel dans le cloud qui permet la gestion de mémoire, de cpu et de capacité de réseau. 

Puisque nous sommes en tant que IAM user nous n'avons pas le droit de voir la facturation et puisqu'il est recommandé d'utilisé un IAM user au lieu du ROOT user nous devons donner la permissions au IAM user de voir la facturation du compte. 

La réflexion par défaut c'est de laisser rouler l'application du serveur en tout temps. Cependant, en tant qu'utilisateur gratuit, il faut absolument désactiver les ressources non utilisé afin de maximiser le compte gratuit.