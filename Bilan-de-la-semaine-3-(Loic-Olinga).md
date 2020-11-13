### Recherches Google Cloud et deploiement du backend [12 novembre]

1. Ouvrir un compte Google Cloud avec son compte Google

2. Aller dans Spring Boot et ajouter le plugin app engine sur maven (dans le POM)

`<plugin>
        <groupId>com.google.cloud.tools</groupId>
        <artifactId>appengine-maven-plugin</artifactId>
        <version>2.1.0</version>
        <configuration>
          <version>1</version>
          <projectId>GCLOUD_CONFIG</projectId>
        </configuration>
      </plugin>
`

3. Sur Spring Boot, creer un dossier appengine et dans celui-ci, creer un fichier app.yaml

4. Dans ce fichier app.yml, ecrire :

 `runtime: java11`

`instance_class: F4`

5. Retourner sur la console Google Cloud, aller sur le dashboard, creer un nouveau projet et prendre note de l'ID de celui-ci

6. Cliquer sur App Engine dans le menu Compute. Cliquer sur Create Application. Selectionner la region us-east1 ou us-east4

7. Retourner sur la console Google Cloud, aller sur le dashboard et cliquer sur le petit icone de shell se situant en haut a droite de l'ecran pour activer le Cloud Shell

8. Entrer `git clone https://github.com/olingaloic/deploiement.git` puis faire `cd deploiement`

9. Entrer `mvn clean` puis `mvn package -DskipTests` et enfin `mvn appengine:run`

**Difficultés**

* La documentation est la plupart du temps desuette et assez eparpillée.

* Lombok marchait partiellement lorsque l'on essayait de run l'application. Certains getters et setters n'etaient pas générés.

* La notion d'IAM sur Google Cloud est differente de celle d'AWS. Sur AWS, le IAM possede une notion de groupe que le IAM de Google Cloud n'a pas. Sur Google Cloud, il faut inviter les collaborateurs comme sur Google Docs ou Google Slides. Cette subtilité nous a quelque peu ralenti. Par exemple, au début, après avoir invité Richard comme collaborateurs, je ne voyais pas le projet qu'il avait créé.

Sources : [Tutoriel de deploiement d'une application Spring Boot par nETSETOS](https://www.youtube.com/watch?v=uPpMcG4txjM&feature=share&fbclid=IwAR0egIHdjv0Aj273BkUDclDb6EQiMdCUDO2elh1lKvjcdDzL_-A8kZ5_-Uc), [Deploiement d'une application Spring Boot (Hello World) par Google Developers](https://developers.google.com/learn/pathways/springboot-google-cloud#codelab-https://developers.google.com/codelabs/cloud-app-engine-springboot)







