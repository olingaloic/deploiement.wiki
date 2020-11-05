### Configuration Front End vers AWS

### Tester sur machine local

Par défaut, Elastic BeanStalk configure le port à **5000**. Nous pouvons le changer dans la configuration d'Elastic Beanstalk, mais n'importe configuration dans Elastic Beanstalk va nous sortir du compte gratuit. Afin de tester localement dans notre machine il faut donc changer notre port dans notre react app vers **5000**.

### Déployer une application REACT dans AWS S3

À date, j'essaie le développement local avec Spring Boot et React où je lance sur http://localhost:5000 pour le serveur Spring, puis je lance npm start sur http://localhost:3000 pour le client React. Je sais que React est le composant frontal avec lequel les clients vont parler, puis Spring sera ce avec quoi React interagit pour les opérations back end.

Une configuration comme celle-ci fonctionne de la même manière dans une configuration AWS Elastic Beanstalk. Pour le faire nous pouvons déployer Spring Boot fichier Jar sur AWS Beanstalk, puis exécuter une build npm pour créer votre application React et la déployer sur AWS S3. Cependant, il faut modifier certains paramètres de l'application pour pointer vers le bon serveur (Beanstalk).

### **Étapes :**
* Il faut aller dans **S3** dans **Services**;
* Créer un compartiment (Bucket);
* Décocher **Bloquer tous les accès publics**;
* Dans le terminal de notre React app taper **npm run build**;
* Charger les fichiers générer dans le compartiment (Bucket);
* Sélectionner l'hébergement de site Web statique dans **Propriétés**, entrez **index.html** pour le document d'index;

**Source :** [Medium - React app sur AWS S3](https://medium.com/serverlessguru/deploy-reactjs-app-with-s3-static-hosting-f640cb49d7e6)

### **Bloquant :** Page blanche (Failed to load resource 404)
**Solution :** Importer le fichier static manquant (31 octobre)

### **Bloquant :** from origin has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. (404)
**Solution :** Annotation CrossOrigin dans le backend de Spring Boot (1 novembre)

**Source :** [Cross-origin resource sharing (CORS)](https://docs.aws.amazon.com/AmazonS3/latest/dev/cors.html)
