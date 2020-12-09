### [8 décembre] REACT build dans Spring (Richard Truong)

### REACT build dans Spring

À la suite de notre discussion lundi dernier avec Carlos, Simon et François, nous voulons évité d'avoir une instance frontend en REACT et une instance backend Spring boot. Pour ce faire il faut changer nos configurations afin de permettre d'appeler un instance de notre application au lieu de deux.

Nous voulons combiner React App avec Spring Boot, vous donnant un seul fichier jar à déployer ça accélère la phase initiale en assemblant tout ce dont nous avons besoin pour que notre frontend REACT fonctionne sans avoir une autre instance de notre part. De cette façon, nous pouvons simplement enregistrer nos fichiers et les modifications seront immédiatement visibles dans le navigateur.

Nous devons ajouter une entrée de proxy dans le frontend avec le fichier « **package.json** » : "proxy": "http://localhost:8080"

Cela garantira que le serveur Web situé au port 3000 envoie par proxy toutes les demandes adressées à http://localhost:3000/* à http://localhost:8080/*, ce qui nous permettra d'appeler le backend sans rencontrer de problèmes CORS.

**Étapes :**
* Copier les configurations dans pom.xml afin d'automatiser la génération du Build;


			<plugin>
				<groupId>com.github.eirslett</groupId>
				<artifactId>frontend-maven-plugin</artifactId>
				<version>1.6</version>
				<configuration>
					<workingDirectory>frontend</workingDirectory>
					<installDirectory>target</installDirectory>
				</configuration>
				<executions>
					<execution>
						<id>install node and npm</id>
						<goals>
							<goal>install-node-and-npm</goal>
						</goals>
						<configuration>
							<nodeVersion>v8.9.4</nodeVersion>
							<npmVersion>5.6.0</npmVersion>
						</configuration>
					</execution>
					<execution>
						<id>npm install</id>
						<goals>
							<goal>npm</goal>
						</goals>
						<configuration>
							<arguments>install</arguments>
						</configuration>
					</execution>
					<execution>
						<id>npm run build</id>
						<goals>
							<goal>npm</goal>
						</goals>
						<configuration>
							<arguments>run build</arguments>
						</configuration>
					</execution>
				</executions>
			</plugin>


* Copier les configurations dans pom.xml afin d'automatiser la génération du Build;


            <plugin>
                <artifactId>maven-antrun-plugin</artifactId>
                <executions>
                    <execution>
                        <phase>generate-resources</phase>
                        <configuration>
                            <target>
                                <copy todir="${project.build.directory}/classes/public">
                                    <fileset dir="${project.basedir}/frontend/build"/>
                                </copy>
                            </target>
                        </configuration>
                        <goals>
                            <goal>run</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>

* Entrer la commande **mvn clean install -DskipTests**;
* Entrer la commande java -jar target/EQ1-420-565-0.0.1-SNAPSHOT.jar;
* Aller dans l'url http://localhost:8080;

### Bloquant : ERREUR 404 - Spring Boot semble confondre l'url au port 8080 avec des requêtes GET dans le backend.

Source : [Créer un fichier .jar pour REACT et Spring Boot](https://medium.com/@mukundmadhav/build-and-deploy-react-app-with-spring-boot-and-mysql-6f888eb0c600)

Solution : https://medium.com/@steve.mu.dev/implement-history-fall-back-in-spring-boot-dd7636f75dea
