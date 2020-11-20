### Recherches et déploiement de l'application React sur Google Cloud (19 novembre)

**Étapes pour déployer une application React sur Google Cloud avec son backend déjà déployé**

1. Au niveau local, dans le fichier _Constants.js_ du frontend, mettre le lien du backend déjà déployé, a savoir https://veille-deploiement.ue.r.appspot.com/ 

2. Sur la console Google Cloud, créer un nouveau projet "React Veille Deploiement" en selectionnant Node.js (optionnel) en langage de programmation

3. Ouvrir la console puis entrer `git clone https://github.com/olingaloic/deploiement.git `puis faire `cd deploiement` et `cd frontend`

4. Faire `npm i` puis `npm run build`

5. Détruire tous les dossiers et fichiers autres que le dossier _build_ généré 

6. Créer puis éditer le fichier app.yaml via les commandes `touch yaml.app` et `vim app.yaml`

7. Insérer les configurations suivantes 

`runtime: nodejs12`
`handlers:`
`- url: /(.*\..+)$`
  `static_files: build/\1`
  `upload: build/(.*\..+)$`
`- url: /.*`
  `static_files: build/index.html`
  `upload: build/index.html`

8. Enregistrer et quitter puis déployer en entrant `gcloud app deploy`

9. Copier le lien de l'application React déployée et la coller dans l’annotation @CrossOrigin des différents controllers de l'application Spring Boot

10. [Redéployer l'application Spring Boot](https://github.com/olingaloic/deploiement/wiki/Bilan-de-la-semaine-3-(Loic-Olinga)) a partir de l'etape 5


Source : [Déployer une application React sur Google Cloud (Medium)](https://medium.com/javascript-in-plain-english/quickly-deploy-your-react-app-on-googles-app-engine-6bb97480cc9c)

**Difficultés :**

* Documentation pour joindre React et Spring Boot un peu éparpillée. Nous avons du donc recouper les informations afin de concilier le redéploiement de notre frontend et de notre backend avec notamment beaucoup d'essais/erreurs.

* Le sprint précédent et un travail pratique de C++ furent chronophages ce qui a eu une incidence sur notre temps consacré au travail de Veille Technologique


**Différences avec AWS :**

* Google Cloud semble être moins gourmand en terme de requête

* Afin de déployer une application sur Google Cloud, il faut passer par la ligne de commande en dernière instance

* Afin de déployer une application sur Google Cloud, on doit créer une application vide puis sur le serveur Google Cloud (donc a distance), cloner le repository du git. Sur AWS, soit on crée une instance Elastic Beanstalk et on importe un .jar (Spring Boot), soit on indique au bucket/compartiment les fichiers générés par un `npm run build` local 






