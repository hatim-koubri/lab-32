# TP 32 — Pipeline CI/CD multi-services

Ce dossier contient une application Spring Boot composée de `car`, `client`, `gateway` et `server_eureka`, un pipeline Jenkins, les images Docker et les fichiers Compose pour SonarQube et le déploiement local.

## État du travail

Le dépôt source cité dans l’énoncé (`https://github.com/lachgar/jenkins2.git`) n’a pas pu être récupéré depuis cette machine, la connexion DNS à GitHub étant indisponible. Le code des quatre services provient de la copie locale déjà présente dans `lab23/ms_rest_template`. Les fichiers du TP 32 ont été ajoutés ici sans modifier cette copie. Les services `car`, `client` et `gateway` de cette copie s’enregistrent auprès de Consul. `server_eureka` est inclus et démarre séparément, mais ces services ne s’enregistrent pas auprès d’Eureka.

Rien n’a été envoyé à GitHub. Les identifiants de services, les webhooks et Ngrok nécessitent encore une configuration sur vos comptes et machines.

## Contenu

- `Jenkinsfile` — build et tests Maven, analyses SonarQube pour `car` et `client`, puis déploiement Docker Compose.
- `sonarqube-compose.yml` — SonarQube et PostgreSQL accessibles sur `http://localhost:9999`.
- `deploy/docker-compose.yml` — MySQL, Consul et les quatre microservices.
- Un `Dockerfile` par microservice.

## Outils à installer

1. **JDK 21** pour exécuter une version actuelle de Jenkins, et **JDK 17** pour compiler le projet conformément à ses POM. Dans Jenkins, déclarer le JDK de build sous le nom `jdk17`.
2. **Maven 3.8 ou plus récent**. Dans Jenkins, déclarer l’installation sous le nom exact `maven`.
3. **Git for Windows**, disponible dans le `PATH` du service Jenkins.
4. **Docker Desktop** avec le moteur Linux et la commande `docker compose` fonctionnelle. Le compte qui exécute le service Jenkins doit pouvoir appeler Docker.
5. **Jenkins** avec les plugins Pipeline, Git, GitHub, SonarQube Scanner et Docker Pipeline. Le trigger webhook du job utilise le plugin GitHub.
6. **Ngrok** et un compte Ngrok, seulement pour recevoir les webhooks GitHub sur un Jenkins local.

SonarQube et PostgreSQL sont démarrés par Docker Compose, ils ne nécessitent pas d’installation Windows séparée. Les images Docker MySQL, Consul et les images Java de base sont téléchargées automatiquement au premier lancement. Jenkins 2.555.1 LTS et les versions plus récentes demandent Java 21 pour le contrôleur et ses agents. Le JDK utilisé pour compiler l’application se configure séparément dans Jenkins.

État constaté sur cette machine pendant la préparation : Git et Maven sont installés. JDK 21 est présent, mais Maven démarre actuellement avec Java 8. JDK 17, Jenkins et Ngrok n’ont pas été détectés. La commande Docker est installée, mais le moteur Docker n’était pas accessible depuis cette session.

## 1. Vérifier les prérequis

Dans PowerShell :

```powershell
java -version
mvn -version
git --version
docker version
docker compose version
```

Dans `Administrer Jenkins` → `Tools`, ajouter une installation JDK nommée `jdk17` et une installation Maven nommée `maven`. Pour chaque installation locale, vérifier que les chemins existent aussi pour le compte de service Jenkins. Le service Jenkins lui-même doit démarrer avec un JDK 21 ou plus récent.

## 2. Démarrer SonarQube

Depuis `lab32` :

```powershell
docker compose -f sonarqube-compose.yml up -d
docker compose -f sonarqube-compose.yml ps
```

Ouvrir `http://localhost:9999`, terminer l’assistant initial et créer deux projets avec les clés `car` et `client`. Générer un jeton d’analyse pour chacun. Conserver les jetons privés et ne pas les inscrire dans les fichiers du projet.

Dans `Administrer Jenkins` → `Plugins`, installer **SonarQube Scanner for Jenkins**. Dans `Administrer Jenkins` → `System` → `SonarQube servers`, créer deux configurations pointant sur `http://localhost:9999` : `SonarQube-Car` avec le jeton de `car`, et `SonarQube-Client` avec celui de `client`. Enregistrer les jetons comme identifiants Jenkins de type **Secret text**.

Pour que Jenkins attende et affiche le Quality Gate, ajouter dans SonarQube le webhook `http://<URL_JENKINS>/sonarqube-webhook/`. Ngrok peut fournir l’URL publique si Jenkins est local.

## 3. Lancer un build local

Le pipeline démarre MySQL et Consul, attend leur état healthy, puis lance les tests Maven. Pour exécuter ces builds manuellement dans PowerShell, démarrer d’abord les dépendances et renseigner les variables attendues par `car` et `client` :

```powershell
docker compose -f deploy/docker-compose.yml up -d --wait mysql consul
$env:SPRING_DATASOURCE_USERNAME = 'root'
$env:SPRING_DATASOURCE_PASSWORD = 'lab32_local_password'
$env:SPRING_CLOUD_CONSUL_HOST = 'localhost'
$env:SPRING_CLOUD_CONSUL_PORT = '8500'
$env:SPRING_DATASOURCE_URL = 'jdbc:mysql://127.0.0.1:3307/carservicedb?createDatabaseIfNotExist=true'
mvn -B -f car/pom.xml clean verify
$env:SPRING_DATASOURCE_URL = 'jdbc:mysql://127.0.0.1:3307/clientservicedb?createDatabaseIfNotExist=true'
mvn -B -f client/pom.xml clean verify
Remove-Item Env:SPRING_DATASOURCE_URL, Env:SPRING_DATASOURCE_USERNAME, Env:SPRING_DATASOURCE_PASSWORD, Env:SPRING_CLOUD_CONSUL_HOST, Env:SPRING_CLOUD_CONSUL_PORT
mvn -B -f gateway/pom.xml clean verify
mvn -B -f server_eureka/pom.xml clean verify
docker compose -f deploy/docker-compose.yml up -d --build
docker compose -f deploy/docker-compose.yml ps
```

Interfaces locales : Consul `http://localhost:8500`, Eureka `http://localhost:8761`, Gateway `http://localhost:8888`, Client `http://localhost:8081` et Car `http://localhost:8082`.

Pour arrêter les conteneurs en gardant les données :

```powershell
docker compose -f deploy/docker-compose.yml down
docker compose -f sonarqube-compose.yml down
```

Pour supprimer aussi les volumes de base de données et les analyses, ajouter `-v` à `down`.

## 4. Créer le job Jenkins

Créer un job **Pipeline**. Dans la configuration, définir le projet GitHub si le dépôt est disponible, cocher **GitHub hook trigger for GITScm polling**, puis configurer le pipeline depuis le `Jenkinsfile` de ce dossier ou depuis SCM. Le pipeline utilise un agent Windows et les commandes `bat`.

Les deux entrées SonarQube doivent garder exactement les noms `SonarQube-Car` et `SonarQube-Client`. Le moteur Docker doit être démarré et accessible depuis le compte de service Jenkins avant l’exécution du stage de déploiement.

## 5. Webhook GitHub avec Ngrok

Dans un terminal, associer le jeton fourni par Ngrok et démarrer le tunnel vers le port Jenkins (8080 par défaut) :

```powershell
ngrok config add-authtoken <VOTRE_JETON_NGROK>
ngrok http 8080
```

Dans les paramètres du dépôt GitHub, ajouter un webhook dont l’URL est `https://<DOMAINE_NGROK>/github-webhook/`, avec `application/json` et l’événement Push. À chaque redémarrage Ngrok, mettre à jour l’URL si elle a changé. Vérifier une livraison réussie dans **Recent Deliveries**.

Le webhook GitHub et l’analyse SonarQube nécessitent que Jenkins, les plugins, le dépôt et les jetons soient configurés. Ils ne peuvent pas être validés hors ligne ou sans accès aux comptes correspondants.

## Contrôles et dépannage

- `mvn ... clean verify` échoue — vérifier JDK 17, `JAVA_HOME`, la disponibilité de Maven Central et la première erreur de compilation.
- Jenkins ne trouve pas Maven ou Java — vérifier les noms d’outils `maven` et `jdk17`, ainsi que les chemins accessibles par le service Jenkins.
- SonarQube ne démarre pas — consulter `docker compose -f sonarqube-compose.yml logs` et vérifier que le port 9999 est libre.
- Le stage Docker échoue — vérifier `docker version` dans le même compte Windows que le service Jenkins et lancer Docker Desktop en mode Linux.
- Le webhook n’active pas de build — vérifier l’URL Ngrok courante, le suffixe `/github-webhook/`, le plugin GitHub et le trigger du job.
- Le dépôt fourni en énoncé et la copie locale ont une configuration de découverte de services différente. Cette copie utilise Consul pour `car`, `client` et `gateway`, tandis que le service nommé `server_eureka` est autonome.
