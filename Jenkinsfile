
pipeline {
    agent any

    stages {

        stage('Checkout Git') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-credentials',
                    url: 'https://github.com/Sinda-sakouhi/DevOps-AppGestionDesProjets.git'
            }
        }

        stage('Build Maven') {
            steps {
                dir('backend/backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw -B clean compile -DskipTests'
                }
            }
        }

        stage('Test') {
            steps {
                dir('backend/backend') {
                    sh './mvnw -B test'
                }
            }
        }

        stage('SonarQube') {
            steps {
                dir('backend/backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh '''
                            ./mvnw -B -U \
                            org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar \
                            -Dsonar.token="$SONAR_AUTH_TOKEN"
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package') {
            steps {
                dir('backend/backend') {
                    sh './mvnw -B package -DskipTests'
                }
            }
        }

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

        stage('Deploy MySQL') {
            steps {
                sh '''
                    docker network inspect app-network >/dev/null 2>&1 ||
                    docker network create app-network

                    if ! docker container inspect mysql >/dev/null 2>&1; then
                        docker volume create mysql-data

                        docker run -d \
                        --name mysql \
                        --network app-network \
                        -e MYSQL_ROOT_PASSWORD=root \
                        -e MYSQL_DATABASE=test_db \
                        -v mysql-data:/var/lib/mysql \
                        --health-cmd="mysqladmin ping -h 127.0.0.1 -uroot -proot --silent" \
                        --health-interval=5s \
                        --health-timeout=3s \
                        --health-retries=20 \
                        mysql:8.0
                    else
                        docker start mysql 2>/dev/null || true
                        docker network connect app-network mysql 2>/dev/null || true
                    fi

                    for i in $(seq 1 60); do
                        if docker exec mysql mysqladmin ping \
                            -h 127.0.0.1 -uroot -proot --silent; then
                            echo "MySQL est prêt !"
                            exit 0
                        fi
                        sleep 5
                    done

                    docker logs mysql
                    exit 1
                '''
            }
        }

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
                        --restart unless-stopped \
                        --network app-network \
                        -p 8081:8080 \
                        -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true" \
                        -e SPRING_DATASOURCE_USERNAME=root \
                        -e SPRING_DATASOURCE_PASSWORD=root \
                        sindasakouhi/backend-app:latest
                    '''
                }
            }
        }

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

                    docker logs backend-app

                    echo "DEPLOIEMENT TERMINE !"
                '''
            }
        }
    }
}

