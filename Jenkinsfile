pipeline {
    agent any
    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }
    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
        timeout(time: 45, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '15'))
    }
    environment {
        REGISTRY = 'localhost:5000'
        IMAGE = 'localhost:5000/backend-app:latest'
        MAVEN_OPTS = '-Xmx512m -Dstyle.color=never'
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build & Test Maven') {
            steps {
                sh '''
                    set -eu
                    TEST_DB=$(docker run -d --rm --label atelier=cd-tests \
                      -p 127.0.0.1::3306 \
                      -e MYSQL_ROOT_PASSWORD=temporary-test-password \
                      -e MYSQL_DATABASE=test_db mysql:8.0)
                    trap 'docker stop "$TEST_DB" >/dev/null 2>&1 || true' EXIT
                    READY=0
                    for i in $(seq 1 150); do
                      if docker exec -e MYSQL_PWD=temporary-test-password "$TEST_DB" \
                        mysql -h 127.0.0.1 -uroot test_db -e 'SELECT 1' >/dev/null 2>&1; then
                        READY=1; break
                      fi
                      sleep 2
                    done
                    if [ "$READY" != 1 ]; then docker logs "$TEST_DB"; exit 1; fi
                    TEST_PORT=$(docker port "$TEST_DB" 3306/tcp | awk -F: '{print $NF}')
                    export SPRING_DATASOURCE_URL="jdbc:mysql://127.0.0.1:$TEST_PORT/test_db"
                    export SPRING_DATASOURCE_USERNAME=root
                    export SPRING_DATASOURCE_PASSWORD=temporary-test-password
                    mvn -B clean verify
                '''
            }
            post {
                always { junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml' }
            }
        }
        stage('Docker Build') {
            steps {
                sh '''
                    set -eu
                    docker build -t backend-app:latest .
                    docker tag backend-app:latest "$IMAGE"
                '''
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'cd-registry', usernameVariable: 'REGISTRY_USER', passwordVariable: 'REGISTRY_PASSWORD')]) {
                    sh '''
                        set -eu
                        set +x
                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT
                        printf '%s' "$REGISTRY_PASSWORD" | docker login "$REGISTRY" -u "$REGISTRY_USER" --password-stdin
                        docker push "$IMAGE"
                    '''
                }
            }
        }
        stage('Deploy with Docker Compose') {
            steps {
                withCredentials([
                    string(credentialsId: 'cd-mysql-root', variable: 'MYSQL_ROOT_PASSWORD'),
                    usernamePassword(credentialsId: 'cd-mysql-app', usernameVariable: 'MYSQL_USER', passwordVariable: 'MYSQL_PASSWORD'),
                    usernamePassword(credentialsId: 'cd-registry', usernameVariable: 'REGISTRY_USER', passwordVariable: 'REGISTRY_PASSWORD')
                ]) {
                    sh '''
                        set -eu
                        set +x
                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT
                        printf '%s' "$REGISTRY_PASSWORD" | docker login "$REGISTRY" -u "$REGISTRY_USER" --password-stdin
                        docker compose config --quiet
                        docker compose pull backend
                        docker compose up -d
                        docker compose ps
                    '''
                }
            }
        }
        stage('Verification avec logs') {
            steps {
                sh '''
                    set -eu
                    READY=0
                    for i in $(seq 1 150); do
                      if curl -fsS http://127.0.0.1:8084/equipe/all > api-response.json 2>/dev/null; then
                        READY=1; break
                      fi
                      sleep 2
                    done
                    docker ps | tee docker-ps.txt
                    docker logs backend-app > backend-logs.txt 2>&1
                    cat backend-logs.txt
                    docker logs mysql > mysql-logs.txt 2>&1
                    tail -n 40 mysql-logs.txt
                    test "$READY" = 1
                    test "$(docker inspect -f '{{.State.Running}}' mysql)" = true
                    test "$(docker inspect -f '{{.State.Running}}' backend-app)" = true
                    grep -E 'Started .*Application' backend-logs.txt
                    curl -fsS http://127.0.0.1:8084/v3/api-docs > openapi.json
                    curl -fsS http://127.0.0.1:8084/swagger-ui/index.html > /dev/null
                    echo 'DEPLOIEMENT VALIDE : API /equipe/all HTTP 200'
                '''
                archiveArtifacts artifacts: 'docker-ps.txt,backend-logs.txt,mysql-logs.txt,api-response.json,openapi.json', fingerprint: true
            }
        }
    }
    post {
        failure {
            sh 'docker logs --tail=80 backend-app 2>/dev/null || true'
        }
    }
}
