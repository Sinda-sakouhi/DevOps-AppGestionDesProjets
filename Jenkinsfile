// Set to true only if the SonarQube scan succeeds
def sonarOk = false

pipeline {
    agent any

    stages {

        // 1. CHECKOUT GIT
        stage('Checkout Git') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-credentials',
                    url: 'https://github.com/Sinda-sakouhi/DevOps-AppGestionDesProjets.git'
            }
        }

        // 2. BUILD MAVEN
        stage('Build Maven') {
            steps {
                dir('backend/backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw -B clean compile -DskipTests'
                }
            }
        }

        // 3. TEST
        stage('Test') {
            steps {
                dir('backend/backend') {
                    sh './mvnw -B clean verify'
                }
                recordCoverage(
                    tools: [[
                        parser: 'JACOCO',
                        pattern: 'backend/backend/target/site/jacoco/jacoco.xml'
                    ]],
                    sourceDirectories: [[path: 'backend/backend/src/main/java']]
                )
            }
        }

        // 4. SONARQUBE (non bloquant)
        stage('SonarQube') {
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') {
                    dir('backend/backend') {
                        withSonarQubeEnv('SonarQube') {
                            withCredentials([string(
                                credentialsId: 'sonarqube-token',
                                variable: 'SONAR_TOKEN'
                            )]) {
                                sh '''
                                    ./mvnw -B -U \
                                    org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar \
                                    -Dsonar.token="$SONAR_TOKEN"
                                '''
                            }
                        }
                    }
                    // Only reached if the scan succeeded
                    script { sonarOk = true }
                }
            }
        }

        // 5. QUALITY GATE (non bloquant, ignoré si Sonar a échoué)
        stage('Quality Gate') {
            when { expression { sonarOk } }
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') {
                    timeout(time: 5, unit: 'MINUTES') {
                        script {
                            def qg = waitForQualityGate abortPipeline: false
                            if (qg.status != 'OK') {
                                echo "Quality Gate : ${qg.status}"
                                unstable("Quality Gate non respecté : ${qg.status}")
                            }
                        }
                    }
                }
            }
        }

        // 6. PACKAGE
        stage('Package') {
            steps {
                dir('backend/backend') {
                    sh './mvnw -B package -DskipTests'
                }
            }
        }

        // 7. DOCKER BUILD
        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t backend-app:latest \
                    -f backend/backend/Dockerfile backend/backend

                    docker tag backend-app:latest \
                    sindasakouhi/backend-app:latest
                '''
            }
        }

        // 8. DOCKER PUSH
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push sindasakouhi/backend-app:latest
                    '''
                }
            }
        }

        // 9. DEPLOY MYSQL
        stage('Deploy MySQL') {
            steps {
                sh '''
                    docker network inspect app-network >/dev/null 2>&1 ||
                    docker network create app-network

                    if docker container inspect mysql >/dev/null 2>&1; then
                        echo "MySQL existe déjà : conservation du conteneur et de ses données"

                        docker start mysql || true
                        docker network connect app-network mysql 2>/dev/null || true
                    else
                        echo "Création du conteneur MySQL"

                        docker volume create mysql-data

                        docker run -d \
                        --name mysql \
                        --network app-network \
                        -v mysql-data:/var/lib/mysql \
                        -e MYSQL_ROOT_PASSWORD=root \
                        -e MYSQL_DATABASE=test_db \
                        --health-cmd="mysqladmin ping -h 127.0.0.1 -uroot -proot --silent" \
                        --health-interval=5s \
                        --health-timeout=3s \
                        --health-retries=20 \
                        mysql:8.0
                    fi

                    echo "Attente du démarrage de MySQL..."

                    for i in $(seq 1 60); do
                        STATUS=$(docker inspect --format='{{.State.Health.Status}}' mysql 2>/dev/null || echo "unknown")

                        if [ "$STATUS" = "healthy" ]; then
                            echo "MySQL est prêt !"
                            exit 0
                        fi

                        sleep 5
                    done

                    echo "ERREUR : MySQL n'est pas prêt"
                    docker logs mysql
                    exit 1
                '''
            }
        }

        // 10. DEPLOY BACKEND
        stage('Deploy Backend') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker rm -f backend-app || true

                        docker pull sindasakouhi/backend-app:latest

                        docker run -d \
                        --name backend-app \
                        --network app-network \
                        --restart unless-stopped \
                        -p 8081:8080 \
                        -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true" \
                        -e SPRING_DATASOURCE_USERNAME=root \
                        -e SPRING_DATASOURCE_PASSWORD=root \
                        sindasakouhi/backend-app:latest
                    '''
                }
            }
        }

        // 11. VERIFICATION
        stage('Verification') {
            steps {
                sh '''
                    echo "Attente du démarrage du Backend..."
                    sleep 30

                    echo "===== CONTENEURS DOCKER ====="
                    docker ps

                    echo "===== VERIFICATION MYSQL ====="
                    docker exec mysql mysqladmin ping -h 127.0.0.1 -uroot -proot

                    echo "===== VERIFICATION BACKEND ====="

                    if [ "$(docker inspect --format='{{.State.Running}}' backend-app)" != "true" ]; then
                        echo "ERREUR : Backend arrêté"
                        docker logs backend-app
                        exit 1
                    fi

                    echo "Backend en cours d'exécution"

                    echo "===== LOGS BACKEND ====="
                    docker logs backend-app

                    echo "DEPLOIEMENT TERMINE !"
                '''
            }
        }
    }
}
