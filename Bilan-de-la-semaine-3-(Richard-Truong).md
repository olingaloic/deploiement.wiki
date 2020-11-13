### [11 novembre] Création compte Google Cloud

**Recherche et initialisation dans la plateforme Google Cloud** 

Consulter un vidéo qui introduit c'est quoi.

Source : [Google Cloud Platform - Tutoriel](https://www.youtube.com/watch?v=vACTtmLWiQY)

**Facturation et limites compte gratuit**

Recherche compte gratuit sur Google Cloud en ce qui concerne les limites du compte et de sa facturation. GCP comme AWS, il nous faut une carte de débit ou de crédit valide afin d'utiliser certains de leurs services en tant qu'usager gratuit.

Source : [Programme gratuit Google Cloud](https://cloud.google.com/free/docs/gcp-free-tier)

**Notion de IAM user avec un groupe** 

Le concept d'IAM dans Google Cloud Platform est différente de celui d'AWS, il faut inviter les collaborateurs comme on le fait sur Google Docs ou sur Google Slides avec un compte Gmail. Au début, on avait beaucoup de difficulté à s'adapter aux outils de GCP notamment lorsqu'on créer des projets nous ne pouvons pas voir ce que l'autre fait.

Source : [Comprendre les rôles](https://cloud.google.com/iam/docs/understanding-roles)

Bloquant : Difficulté à s'adapter avec l'interface de Google Cloud Platform.

### [12 novembre] Recherche déploiement Spring Boot dans GCP (Google Cloud Platform)

Suivre un des exercices sur **CodeLab** afin de déployer une application Spring Boot sur GCP (Google Cloud Platform). Reprendre les mêmes étapes afin de déployer le backend de notre Sprint 3 du projet intégré.

**Étapes :**
* Créer un projet dans GCP;
* Ajout dans pom.xml;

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
* mkdir -p src/main/appengine/;
* touch src/main/appengine/app.yaml;

`
runtime: java11
`
`
instance_class: F4
`

* Aller sur la console de GCP dans le navigateur;
* Cloner l'application sur Github avec git clone -b google https://github.com/olingaloic/deploiement.git;
* Entrer dans le répertoire avec cd deploiement;
* Générer le fichier jar avec mvn clean package;
* Déployer l'application avec mvn -DskipTests package appengine:deploy;

Source : [Google Cloud Platform - CodeLab - Spring Boot](https://developers.google.com/learn/pathways/springboot-google-cloud#codelab-https://developers.google.com/codelabs/cloud-app-engine-springboot)

**Bloquants :** 
* La documentation est la plupart du temps désuète. Par exemple : Java 11 n'est pas supporté ou il faut installer Google Cloud SDK sur windows;
* Lombok fonctionne à moitié dans GCP. Certains getters et setters n'étaient pas reconnu dans certains model avec l'annotation @Data;

 