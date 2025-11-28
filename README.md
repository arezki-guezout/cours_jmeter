DOC1 : https://github.com/jmeter-maven-plugin/jmeter-maven-plugin/wiki/Basic-Configuration
# 1- Installation et Configuration
- Sur VScode, installez l'extension **Extension Pack for Java**, puis faites **Ctrl+Shift+P** => **Java: Create Java Project** => **Maven** => **No Archetypre** => puis fournissez le GroupID et l'ArtifactID de votre choix.
- Dans le fichier **pom.xml**, modifiez le version de maven compiler à 1.8
- Ajoutez les dépendances Junit
`````xml
<dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.junit</groupId>
                <artifactId>junit-bom</artifactId>
                <version>5.13.1</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
````
- Ajoutez au fichier **pom.xml** la partie build fourni en DOC1:
````xml
<build>
            <plugins>
                <plugin>
                <groupId>com.lazerycode.jmeter</groupId>
                <artifactId>jmeter-maven-plugin</artifactId>
                <version>3.6.0</version>
                <executions>
                    <!-- Generate JMeter configuration -->
                    <execution>
                        <id>configuration</id>
                        <goals>
                            <goal>configure</goal>
                        </goals>
                    </execution>
                    <!-- Run JMeter tests -->
                    <execution>
                        <id>jmeter-tests</id>
                        <goals>
                            <goal>jmeter</goal>
                        </goals>
                    </execution>
                    <!-- Fail build on errors in test -->
                    <execution>
                        <id>jmeter-check-results</id>
                        <goals>
                            <goal>results</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            </plugins>
        </build>
````
- Lancez la commande `mvn clean compile` afin de compiler votre projet Maven
- Créez le répértoire **jmeter** sous **src/test**, c'est ici que vous allez enregistrer vos **Plans de tests *.jmx**.
# 2- Structure du test jmeter
- Pour ouvrir JMETER, lancez la commande `mvn jmeter:configure jmeter:gui`
- 1. Plan de test: c'est un fichier ***.jmx** qui va contenir tous les autres objets qu'on va créer. c'est ce plan qu'on enregistre dans le dossier **src/test/jmeter** que vous avez créer à l'étape précedente.
- 2. Thread Group: c'est l'objet qui permet de simuler vos utilisateurs virtuels, pour le créer **Click Droit** sur votre plan de test => **Ajouter** => **Moteur d'utilisateurs** => **Groupe d'unité**
- 3. Requête HTTP: permet de préparer la requête HTTP à tester, pour le créer **Click Droit** sur votre Groupe d'unité => **Ajouter** => **Echantillons** => **Requête HTTP** 
- 4. Arbre de Résultat:  permet de visualiser le résultats de vos requêtes, pour le créer **Click Droit** sur votre Groupe d'unité => **Ajouter** => **Récepteurs** => **Arbres de résultats**
- 5. Gestionnaire d'entêtes: permet de configurer l'entêtes de vos requêtes, notemment d'ajouter les attributs **Content-Type** et **Authorization**, pour le créer **Click Droit** sur votre Groupe d'unité => **Ajouter** => **Configurations** => **Gestionnaire d'Entêtes**
- 6. Assertions: permet de valider la réussite ou l'echec d'un test, pour le créer **Click Droit** sur votre Groupe d'unité => **Ajouter** => **Assertions** => *Choisir le type d'assertion que l'on souhaite*
- 7. Variables: permettent de prédéfinir des variables statiques ou aléatoire afin de dynamiser vos tests, pour le créer **Click Droit** sur votre Groupe d'unité => **Ajouter** => **Configurations** => *Choisir entre Variable pré-définis ou aléatoires*
- 8. Extracteur JSON: permet de récupérer tout ou une partie du résultat d'une requête afin de la sauvegarder dans une variable, pour le créer **Click Droit** sur votre **Requête HTTP** => **Ajouter** => **Post-Processeur** => **Extracteur JSON**
**Remarque:** l'extracteur json doit se faire à l'intérieure de la requête car il est appeler pour toutes les requêtes qui se trouve au même niveau ou en dessous, donc la variable extraite peut être écrasé pour les requêtes suivantes.
- 9. DataSource: permet de lancer vos tests avec un jeux de données, pour le créer **Click Droit** sur votre Groupe d'unité => **Ajouter** => **Configuration** => **Sources de données CSV**
# 3- Génération de rapport et lancement des tests automatique
- Dans votre fichier **pom.xml**, ajoutez (aprés les extensions) la configuration suivante:
````xml
<configuration>
    <!-- Generation de rapport-->
    <generateReports>true</generateReports> 
</configuration>
````
- Pour lancer vos tests, faites `mvn clean compile`, puis `mvn jmeter:jmeter`
- Un rapport HTML devrait être générer dans **target/jmeter/reports/<nom_plan_test>/index.html**.
# 4- WebDriver
**CONFLIT :** lors de l’ajout du WebDriver dans le fichier pom.xml, celui-ci interferera avec la
génération de rapport, ce qui fait qu’aucun rapport ne sera générer pour les tests API. Vous pouvez
séparer les projets (créer des fichier *.jmx séparées) pour garder la génération de rapports coté API.
- Dans le fichier **pom.xml**, ajoutez ce code dans la configuration du plugin (juste aprés la génération de rapport)
````xml
<!-- Installation du WebDriver -->
<jmeterExtensions>
    <artifact>kg.apc:jmeter-plugins-webdriver:4.13.0.2</artifact>
</jmeterExtensions>
````
- Ajoutez également la dépendance Selenium dans la balise **dependencies**
```xml
<dependency>
	<groupId>org.seleniumhq.selenium</groupId>
	<artifactId>selenium-java</artifactId>
	<version>4.30.0</version>
</dependency>
```
- Recompilez votre projet avec `mvn clean compile`, puis relancez l'interface de JMETER avec `mvn jmeter:configure jmeter:gui`
- Dans JMETER, vous devriez trouver vos driver en faisant un **Click Droit** sur votre Groupe d'unité => **Ajouter** => **Configuration** => **jp@gc ***.
- l'objet **jp@gc - Remote Driver Config** peut être utilisé pour configurer Sélénium Grid.
- Pour écrire votre test, ajoutez un Web Driver Sampler en faisant un **Click Droit** sur votre Groupe d'unité => **Ajouter** => **Echantillons** => **jp@gc - WebDriver Sampler**
- Voici un exemple de test Front écrit en langae groovy (à ajouter dans le **WebDriver Sampler** )
````groovy
WDS.sampleResult.sampleStart()// start time measurement

import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.Wait;
import org.openqa.selenium.support.ui.WebDriverWait;
import java.time.Duration;

import org.openqa.selenium.By
WDS.browser.manage().timeouts().implicitlyWait(Duration.ofSeconds(3))

WDS.browser.get("https://www.saucedemo.com") 


def username = WDS.browser.findElement(By.id("user-name"))
username.sendKeys("standard_user")

def password = WDS.browser.findElement(By.id("password"))
password.sendKeys("secret_sauce")

def loginButton = WDS.browser.findElement(By.id("login-button"))
loginButton.click()
def wait = new WebDriverWait(WDS.browser, Duration.ofSeconds(5)); 
def titleElement =wait.until(ExpectedConditions.visibilityOfElementLocated(By.cssSelector("[data-test="title"]")))
def titleText = titleElement.getText();

if (titleText != "Products") {
  WDS.sampleResult.setSuccessful(false)
  WDS.sampleResult.setResponseMessage("Expected title to be 'Products', but got: '" + titleText + "'")
}

WDS.sampleResult.sampleEnd() // stop time measurement
````
# 5- Test BDD
- Pour faire des tests sur vos Bases de données, vous devrez ajouter à votre projet le driver de votre SGBD. Dans votre fichier **pom.xml**, ajoutez la configuration suivante (aprés celle du WebDriver)
```xml
<testPlanLibraries>
    <artifact>mysql:mysql-connector-java:8.0.30</artifact>
</testPlanLibraries>
```
- Recompilez votre projet avec `mvn clean compile`, puis relancez l'interface de JMETER avec `mvn jmeter:configure jmeter:gui`
- Dans JMETER, configurez votre chaine de connexion via l'objet **Connexion JDBC** que vous pouver ajouter à votre plan de test en faisant un **Click Droit** sur votre Groupe d'unité => **Ajouter** => **Configuration** => **Connexion JDBC**
- Créez votre requêtes SQL en faisant un **Click Droit** sur votre Groupe d'unité => **Ajouter** => **Echantillons** => **Requêtes JDBC**