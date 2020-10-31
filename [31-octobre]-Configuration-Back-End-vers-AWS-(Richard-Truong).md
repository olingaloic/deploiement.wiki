### Configuration Back End vers AWS 

Build un fichier jar de l'application Spring Boot

**Bloquant :** mvn clean package **Fatal error compiling: invalid target release: 11 -> [Help 1]**

**Solution :** 
* Étape 1) Installez JDK et ajoutez la variable d'environnement «JAVA_HOME»
* Étape 2) Téléchargez Maven et ajoutez les variables d'environnement «MAVEN_HOME» et «M2_HOME»
* Étape 3) Incluez le répertoire dans la variable «PATH»

**Source :** https://keepgrowing.in/tools/debugging-the-fatal-error-compiling-invalid-target-release-11-issue-how-to-switch-your-development-environment-and-intellij-settings-to-java-11/