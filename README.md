# Spring Boot DevOps - Jenkins et Docker Compose

Depot : https://github.com/Ahmedbenmansour16/spring-boot-devops
Source pedagogique : https://github.com/Alaa-Rami/DevOps-AppGestionDesProjets

## Structure

```text
spring-boot-devops/
|-- src/
|-- pom.xml
|-- Dockerfile
|-- docker-compose.yml
|-- Jenkinsfile
`-- README.md
```

## Pipeline

1. **Checkout** : recuperation de main depuis Git.
2. **Build & Test Maven** : `mvn -B clean verify` avec une base MySQL temporaire isolee, supprimee a la fin des tests.
3. **Docker Build** : construction de `backend-app:latest`, puis tag `localhost:5000/backend-app:latest`.
4. **Docker Push** : publication au registre prive via les Credentials Jenkins.
5. **Deploy with Docker Compose** : validation de la configuration, `docker compose pull backend`, puis **`docker compose up -d`**. Le backend attend que MySQL soit healthy.
6. **Verification avec logs** : controle des conteneurs, requete HTTP sur `/equipe/all`, verification de Swagger et archivage des logs.

## Configuration

La VM Ubuntu est accessible sur `192.168.33.10`. Jenkins utilise les outils `JAVA_HOME` et `M2_HOME` et doit avoir acces a Docker et Docker Compose.

| Credential Jenkins | Type | Usage |
|---|---|---|
| cd-registry | Username with password | Push et pull du registre prive |
| cd-mysql-root | Secret text | Initialisation MySQL |
| cd-mysql-app | Username with password | Utilisateur applicatif MySQL |

Les secrets sont injectes par Jenkins et ne sont pas versionnes. Le registre Distribution est accessible sur `https://localhost:5000` dans la VM, avec TLS et authentification. Docker approuve son certificat via `/etc/docker/certs.d/localhost:5000/ca.crt`.

Compose cree les conteneurs **mysql** et **backend-app** sur un reseau commun. La connexion utilise `jdbc:mysql://mysql:3306/test_db`. Le port MySQL n'est pas publie sur la VM. Le volume externe **cd-mysql-data** conserve les donnees de l'atelier precedent. Sur une nouvelle machine, creer ce volume avec `docker volume create cd-mysql-data`. Changer les variables MYSQL_PASSWORD ne change pas le mot de passe d'un compte deja initialise dans ce volume.

## Execution et verification

Depuis Jenkins, ouvrir le job et cliquer sur **Build Now** :
http://192.168.33.10:8080/job/spring-boot-devops-cd/

Pour un lancement manuel de Compose, fournir les trois variables MYSQL_ROOT_PASSWORD, MYSQL_USER et MYSQL_PASSWORD dans l'environnement ainsi que l'authentification Docker au registre. Ne pas les ecrire dans Git ni les afficher dans les captures.

```sh
docker compose config --quiet
docker compose pull backend
docker compose up -d
docker ps
docker logs backend-app
docker logs mysql
```

Les artefacts Jenkins contiennent `docker-ps.txt`, `backend-logs.txt`, `mysql-logs.txt`, `api-response.json` et `openapi.json`.

## Test fonctionnel Swagger

Ouvrir http://192.168.33.10:8084/swagger-ui/index.html.

1. Ouvrir `POST /equipe/add`, cliquer **Try it out**.
2. Envoyer `{"nom":"Equipe test Compose","specialite":"DevOps"}`.
3. Verifier la reponse HTTP 200 et l'identifiant attribue.
4. Executer `GET /equipe/all` et retrouver cette equipe.
5. Pour confirmer directement l'ecriture en base :

```sh
docker exec mysql sh -c 'MYSQL_PWD="$MYSQL_PASSWORD" mysql -u"$MYSQL_USER" test_db -e "SELECT id, nom, specialite FROM equipes;"'
```

## Captures pour le rendu

- Jenkins : build SUCCESS et stage Deploy with Docker Compose termine.
- Docker : `docker ps` avec mysql et backend-app en cours d'execution.
- Logs backend : ligne Started ... Application.
- Logs MySQL : ready for connections sur le port 3306.
- Swagger : endpoint execute, code HTTP 200 et resultat visible.

## References

- https://docs.docker.com/compose/how-tos/startup-order/
- https://springdoc.org/
- https://www.jenkins.io/doc/pipeline/steps/credentials-binding/
