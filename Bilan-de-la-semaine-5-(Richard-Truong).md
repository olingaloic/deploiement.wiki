### Création de compte Azure (Gratuit/Personnel) (22 novembre 2020)
Afin de commencer sur Azure, il faut avoir accès au portal d'azure (https://portal.azure.com) en créant  un compte Azure. Après la création du compte essai gratuit, nous aurons 12 mois d'essai gratuit avec 260 crédit à utiliser durant cette période.

### Prérequis : 
* Une carte valide débit ou crédit.

### Étapes : 

* Cliquer sur créer un compte;
* Remplissez les champs demandés;
* Entrez votre carte de débit/crédit; 
* Sélectionner plan basique (Gratuit);

**Source :** https://azure.microsoft.com/en-ca/

### Bloquant : aucun

### Création de Azure Web App (23 novembre 2020)

Pourquoi Azure Web App ? Azure est l'une des leaders dans le domaine du cloud avec AWS et GCP, elle offre une centaines de services ce qui peut devenir difficile à savoir par où commencer c'est pour cette raison que j'ai décidé de prendre Azure Web App elle nous permet de déployer facilement divers application sur le cloud relativement facilement. Peu importe on déploie un fichier .jar ou un fichier .war en réalité on déploie un docker container

### Étapes : 

* Aller sur https://portal.azure.com;
* Cliquer sur **créer une ressource**;
* Entrer dans le champ **web app**;
* Cliquer sur **Créer**;
* Créer un **Groupe de ressources** dans notre cas nous avons un frontend et un backend alors ça permet de regrouper les deux dans le même groupe de ressource (first-azure-application);
* Sélectionner la **Pile d'exécution** à Java 11 et Java SE, avec Java SE seulement l'environnement de Linux est supporté;
* Sélectionner la région **West Europe**; 
* Choisir le B1 dans le **Plan App Service** qui nous convient le plus;
* Cliquer sur le bouton **Vérifier et créer**;
* Copier le lien de l'application démo déployer https://azure-veille-technologique.azurewebsites.net;

Journaux (Flux de journaux) par défaut désactiver il faut l'activité dans les options App Service Logs et mettre une rétention des journaux d'au moins un jour.

**Gestion des coûts :**

En générale l'optimisation des coûts consiste principalement les capabilités (features) + capacité (memory) = coût augmentant donc il est essentiel de choisir le bon plan de service qui nous convient. De plus, la région peut avoir un effet sur le coûts et les services disponible. Quand nous avons terminer nos testes ils faut fermer nos instances qui roule en arrière plan car la facturation se fait même lorsqu'aucun ressource est utiliser alors afin de minimiser les coûts grâce au Groupe de ressources se processus se fait très rapidement. Généralement, il est idéal de regarder la consommation de nos ressource quotidiennement en raison que notre application roule de façon continue. C'est dans la section abonnement qu'on voit toute nos ressources. Notre essaie gratuit avec crédit dure seulement 30 jours alors idéalement de laisser un buffer de 5 à 10 jours avant de tout. supprimer.

Aller dans Gestion des coûts + facturation => budgets afin de se mettre des limites avec des avertissements par courriel. De plus, une condition pourcentage du budget peut être mis en place.

**Source :** [C'est quoi Azure Web App](https://docs.microsoft.com/en-us/azure/app-service/overview)

**Source :** [Plan de service - coûts](https://medium.com/@zaab_it/azure-app-service-plan-tiers-f07d5e22297a)

### Bloquant : aucun

### Déployer Spring Boot sur Azure Web App (25 novembre 2020)

### Étapes : 

* Importer le projet sur le GitHub dans la branche **azure**;
* Configurer le azure plugins dans le pom.xml de maven;

			<plugin>
				<groupId>com.microsoft.azure</groupId>
				<artifactId>azure-webapp-maven-plugin</artifactId>
				<version>1.7.0</version>
			</plugin>
* Rouler la config de maven azure dans le git bash et entrer la commande **mvn azure-webapp:config**;
* Sélectionner l'option 1 pour Linux et Java 11 et confirmer votre choix avec Y pour sauvegarder la configuration dans le pom.xml;
         
         <configuration>
          <schemaVersion>V2</schemaVersion>
          <resourceGroup>EQ1-420-565-1606362108213-rg</resourceGroup>
          <appName>EQ1-420-565-1606362108213</appName>
          <pricingTier>P1v2</pricingTier>
          <region>westeurope</region>
          <runtime>
            <os>linux</os>
            <javaVersion>java11</javaVersion>
            <webContainer>java11</webContainer>
          </runtime>
          <deployment>
            <resources>
              <resource>
                <directory>${project.basedir}/target</directory>
                <includes>
                  <include>*.jar</include>
                </includes>
              </resource>
            </resources>
          </deployment>
        </configuration>
* Ajouter les configurations manquantes dans la configuration du pom.xml, notamment le port par défaut et changer le plan de service, le appName va déterminer le nom du site URL;

         <configuration>
          <schemaVersion>V2</schemaVersion>
          <resourceGroup>EQ1-420-565-rg</resourceGroup>
          <appName>EQ1-420-565-veille-technologique</appName>
          <pricingTier>B1</pricingTier>
		<appSettings>
			<property>
				<name>JAVA_OPTS</name>
				<value>-Dserver.port=80</value>
			</property>
		</appSettings>
          <region>westeurope</region>
          <runtime>
            <os>linux</os>
            <javaVersion>java11</javaVersion>
            <webContainer>java11</webContainer>
          </runtime>
          <deployment>
            <resources>
              <resource>
                <directory>${project.basedir}/target</directory>
                <includes>
                  <include>*.jar</include>
                </includes>
              </resource>
            </resources>
          </deployment>
        </configuration>
 

Pour déployer notre Azure app il faut simplement entrer la commande **mvn azure-webapp:deploy**, mais par défaut azure ne sais pas dans quelle compte nous referons. Il faut installer le Azure CLI afin de se connecter à notre compte car sinon il nous retourne une exception.

* Installer Azure CLI https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest pour nous ça va être sur windows;
* Ouvrir un command prompt en tant qu'Administrateur;

echo  "C:\Program Files (x86)\Microsoft SDKs\Azure\CLI2\wbin\az.cmd" $1 $2 $3 $4 $5 $6 $7 $8 $9 ${10} ${11} ${12} ${13} ${14} ${15} > "%SYSTEMROOT%\az"
* Tester la version avec **az --version**;
* Entrer la commande az login;
* Connecter au compte Azure à partir du navigateur qui va s'ouvrir;
* Créer le fichier .jar mvn clean install;
* Déployer notre Azure app il faut simplement entrer la commande **mvn azure-webapp:deploy**;

### Bloquant : installation Azure CLI sur Windows 10, Git Bash az non reconnu.

**Source :** [Déploiement Spring Boot dans Azure](https://docs.microsoft.com/en-us/azure/developer/java/spring-framework/spring-boot-starters-for-azure)

### Déployer Spring Boot sur Azure Web App (26 novembre 2020)

Nous voulons maintenant connecter notre application REACT de notre frontend avec notre application Spring Boot de notre backend.

### Étapes : 

* Aller changer l'url de l'api dans la component **contants.js**;
* Entrer **npm run build**;
* Aller dans **cd build/** où se trouve le fichier contenu **index.html**;
* Créer un Azure html server avec la command **az webapp up --name frontend-eq1-420-565-veille-technologique --plan ServicePlan22dfffc5-344a-450e --resource-group EQ1-420-565-rg --location westeurope*;
* Changer la configuration de plan de service de B1 vers P1v2; 
* Faire un scale up pour permettre de changer la capacité de la mémoire de notre machine;
* Changer l'url dans l'annotation @CrossOrigin dans les contrôleurs;
* Redéployer l'application du backend vers Azure Web App; 

Les plan, resource-group et location va dépendre de vos configuration dans Azure Web App.

### Bloquant : quota sur limite sur les régions et **Container didn't respond to HTTP pings on port: 8080, failing site start. Azure Linux web service**

### Setup variable d'environnement sur Azure Web App (26 novembre 2020)

Nous voulons éviter de hardcoded nos liens url vers nos deux applications de frontend et de backend.

### Étapes : 

* TO DO...

### Bloquant : Non fonctionnel, tentative non réussite d'implémenter les variables d'environnement.

**Source :** [Variable d'environnement dans Spring Boot](https://docs.microsoft.com/en-us/azure/azure-app-configuration/quickstart-java-spring-app)