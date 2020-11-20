### Déploiement de React app sur Google Cloud (19 novembre)

Nous avons réussi à déployer le backend de notre application avec Spring Boot, mais il nous reste à faire le même avec le frontend avec REACT sur Google Cloud Platform. Afin de déployer une application sur Google Cloud Platform, on doit créer une application vide sur le Cloud Shell et cloner le repository du git.

**Étapes :**

* Mettre le lien du backend déjà déployé dans le fichier **Constants.js** du frontend https://veille-deploiement.ue.r.appspot.com/ 
* Sur la console Google Cloud, créer un nouveau projet "React Veille Deploiement" en selectionnant Node.js (optionnel) en langage de programmation
* Cloner le projet à partir du Github **git clone https://github.com/olingaloic/deploiement.git**
* Entrer **cd deploiement/frontend** et faire **npm install** puis **npm run build**
* Supprimer tous les fichiers autres que le dossier **build** généré 
* Insérer les configurations suivantes dans le fichier app.yaml via les commandes **touch yaml.app** et **vim app.yaml**

`runtime: nodejs12`
`handlers:`
`- url: /(.*\..+)$`
  `static_files: build/\1`
  `upload: build/(.*\..+)$`
`- url: /.*`
  `static_files: build/index.html`
  `upload: build/index.html`

* Enregistrer et quitter puis déployer en entrant **gcloud app deploy**
* Copier le lien de l'application React déployée et la coller dans l’annotation @CrossOrigin des différents contrôleur de l'application Spring Boot
* Redéployer l'application Spring Boot à partir des étapes de la semaine 3


Source : [Déployer une application React dans Google Cloud Platfrom](https://medium.com/javascript-in-plain-english/quickly-deploy-your-react-app-on-googles-app-engine-6bb97480cc9c)

**Difficultés :**

* La documentation pour connecter React au backend Spring Boot est difficile à trouver ce qui à nécessité beaucoup d'essais et erreurs.
* La fatigue provenant du sprint du projet intégré et un tp en cpp a eu un impact sur notre temps consacré au travail.


**Remarques :**

* Google Cloud Platform semble être moins coûteux en terme de requête que AWS.
* Google Cloud Platform ne semble pas être autant coûteux que AWS.
* Google Cloud Platform nous oblige à passer par le Cloud Shell au lieu d'une interface comme AWS. Dans AWS, on crée une instance Elastic Beanstalk et on importait un fichier .jar manuellement à partir de notre dossier d'explorateur sur Windows au lieu de la commande de ligne.