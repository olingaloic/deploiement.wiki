### Configuration Back End vers AWS 

### Build un fichier jar de l'application Spring Boot

Dans le terminal d'Intellij taper la command **mvn clean package** pour générer le fichier jar.

### Bloquant : mvn clean package Fatal error compiling: invalid target release: 11 -> [Help 1]

**Solution :** 
* Étape 1) Installez JDK et ajoutez la variable d'environnement «JAVA_HOME»
* Étape 2) Téléchargez Maven et ajoutez les variables d'environnement «MAVEN_HOME» et «M2_HOME»
* Étape 3) Incluez le répertoire dans la variable «PATH»

**Source :** [Troubleshooting intellij Java 11](https://keepgrowing.in/tools/debugging-the-fatal-error-compiling-invalid-target-release-11-issue-how-to-switch-your-development-environment-and-intellij-settings-to-java-11/)

### Déployer sur Elastic BeanStalk

Dans amazon Elastic BeanStalk il faut cliquer sur le button **charger et déployer** et sélectionner notre fichier jar. Après quand Elastic BeanStalk à terminer de déployer notre application de notre back end si on clique sur l'url ça nous mène à une page erreur 404, c'est normal il faut simplement mettre nos endpoints (mapping) à la fin de l'url.

**Source :** [Documentation AWS - Spring Boot avec Elastic BeanStalk](https://aws.amazon.com/fr/blogs/devops/deploying-a-spring-boot-application-on-aws-using-aws-elastic-beanstalk/)