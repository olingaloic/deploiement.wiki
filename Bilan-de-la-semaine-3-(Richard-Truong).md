### [11 novembre] Création compte Google Cloud

Recherche et initialisation dans la plateforme Google Cloud. Consulter un vidéo qui introduit c'est quoi.

Source : [Google Cloud Platform - Tutoriel](https://www.youtube.com/watch?v=vACTtmLWiQY)

Recherche compte gratuit sur Google Cloud en ce qui concerne les limites du compte et de sa facturation.

Source : [Programme gratuit Google Cloud](https://cloud.google.com/free/docs/gcp-free-tier)

Notion de IAM user avec un groupe. VS AWS

Source : [Comprendre les rôles](https://cloud.google.com/iam/docs/understanding-roles)

Bloquant : Difficulté à s'adapter avec l'interface de Google.

### [12 novembre] Recherche déploiement Spring Boot dans GCP (Google Cloud Platform)

Suivre un des exercices sur **CodeLab** afin de déployer une application Spring Boot sur GCP (Google Cloud Platform). Reprendre les mêmes étapes afin de déployer le backend de notre Sprint 3 du projet intégré.

Étapes : 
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
instance_class: F4
`

* git clone -b google https://github.com/olingaloic/deploiement.git;
* cd deploiement;
* mvn clean package;
* ...

Source : [Google Cloud Platform - CodeLab - Spring Boot](https://developers.google.com/learn/pathways/springboot-google-cloud#codelab-https://developers.google.com/codelabs/cloud-app-engine-springboot)

Bloquant : La documentation désuète et peu abondante.

Bloquant : Générer les fichiers jar de l'application Spring Boot.

Bloquant : Configuration du backend, notamment le port, les tests et lombok (Getter et Setter) en roulant l'application.

 