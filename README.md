# Spring Boot DevOps - Automatisation CD avec Jenkins

Projet realise a partir du backend de l'atelier CI :
https://github.com/Ahmedbenmansour16/devops-backend-jenkins

Source pedagogique : https://github.com/Alaa-Rami/DevOps-AppGestionDesProjets

## Structure

```text
spring-boot-devops/
|-- src/
|-- pom.xml
|-- Dockerfile
|-- Jenkinsfile
`-- README.md
```

Les fichiers `.gitignore` et `.dockerignore` excluent les fichiers generes et limitent le contexte Docker.

## Pipeline et exigences

1. **Checkout** : recuperation du depot Git par Jenkins (Pipeline script from SCM).
2. **Build & Test Maven** : `mvn -B clean verify`, sans desactiver les tests. Une base MySQL temporaire isole les tests de la base deployee et est supprimee apres cette etape.
3. **Docker Build** : construction de `backend-app:latest` avec le Dockerfile et le JAR `target/backend-1.0.0.jar`.
4. **Docker Push** : tag `localhost:5000/backend-app:latest`, authentification via Jenkins Credentials et publication dans le registre prive.
5. **Deploiement MySQL** : lancement du conteneur **mysql**, reseau `cd-network`, volume persistant `cd-mysql-data`. Attente d'une requete SQL reussie.
6. **Deploiement backend-app** : arret puis suppression de l'ancien conteneur s'il existe, `docker pull`, puis `docker run --name backend-app`.
7. **Verification avec logs** : `docker ps`, `docker logs backend-app`, verification des deux conteneurs et HTTP 200 sur `/equipe/all`.

## Environnement

- VM Ubuntu 22.04 : `192.168.33.10` ; Docker Engine et Maven installes.
- Application compilee pour Java 17 ; image d'execution `eclipse-temurin:17-jre`.
- Jenkins : http://192.168.33.10:8080/job/spring-boot-devops-cd/
- API : http://192.168.33.10:8084/equipe/all
- MySQL : `mysql:3306` dans le reseau Docker ; base `test_db`, utilisateur applicatif `devops`.
- Le port MySQL n'est pas publie sur l'hote.

## Registre prive et Credentials

Le registre **Distribution registry:3** est heberge dans la VM, sur `https://localhost:5000`, avec TLS et authentification htpasswd. Le port est lie exclusivement a `127.0.0.1`. Il n'est pas un depot public Docker Hub. Le volume `cd-registry-data` conserve les images.

Le certificat local est approuve par Docker via `/etc/docker/certs.d/localhost:5000/ca.crt`. Un acces anonyme doit renvoyer HTTP 401.

Credentials Jenkins requis (leurs valeurs ne sont jamais stockees dans ce depot) :

| ID | Type | Usage |
|---|---|---|
| `cd-registry` | Username with password | Login, push et pull du registre prive |
| `cd-mysql-root` | Secret text | Initialisation de MySQL |
| `cd-mysql-app` | Username with password | Connexion applicative a MySQL |

`docker login --password-stdin` utilise un dossier de configuration temporaire supprime en fin d'etape. Le backend utilise un compte MySQL dedie, pas root.

Les outils Jenkins doivent etre nommes `JAVA_HOME` (JDK) et `M2_HOME` (Maven), conformement a la configuration de l'atelier CI. L'utilisateur du service Jenkins appartient au groupe `docker` ; redemarrer Jenkins apres ajout au groupe.

## Reexecuter le pipeline

1. Demarrer la VM depuis PowerShell : `cd C:\Users\MSI\Vagrant\ubuntu`, puis `vagrant up`.
2. Ouvrir Jenkins et le job `spring-boot-devops-cd`.
3. Verifier SCM : ce depot, branche `main`, chemin `Jenkinsfile`.
4. Cliquer sur **Build Now** et attendre **SUCCESS**.
5. Consulter les resultats des tests et les artefacts `docker-ps.txt`, `backend-logs.txt`, `api-response.json`.

Le registre et les Credentials doivent etre provisionnes avant la premiere execution sur une autre machine. Ce Jenkinsfile cible la VM pedagogique ; `localhost` designe cette VM. Ne pas changer les secrets MySQL sans mettre a jour les comptes deja enregistres dans le volume. Les conteneurs existants portant les noms cibles doivent appartenir a cet atelier (label `atelier=cd`).

## Commandes Docker principales

```sh
docker build -t backend-app:latest .
docker tag backend-app:latest localhost:5000/backend-app:latest
# Authentification effectuee dans Jenkins avec les Credentials :
printf '%s' "$REGISTRY_PASSWORD" | docker login localhost:5000 -u "$REGISTRY_USER" --password-stdin
docker push localhost:5000/backend-app:latest
docker network create cd-network
docker volume create cd-mysql-data
# Les commandes docker run completes et les variables sont dans Jenkinsfile.
docker stop backend-app
docker rm backend-app
docker pull localhost:5000/backend-app:latest
docker ps
docker logs backend-app
curl -i http://127.0.0.1:8084/equipe/all
```

## Livrables

Le depot contient les sources, le POM, le Dockerfile, le Jenkinsfile et ce README. Le rapport PDF accompagne le depot avec les etapes, les commandes et des captures reelles : pipeline SUCCESS, conteneurs `mysql`/`backend-app`, logs de demarrage Spring Boot.

## References

- https://www.jenkins.io/doc/pipeline/steps/credentials-binding/
- https://distribution.github.io/distribution/about/deploying/
- https://docs.docker.com/engine/security/certificates/
