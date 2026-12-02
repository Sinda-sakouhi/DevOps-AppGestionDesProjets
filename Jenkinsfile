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
                    sh './mvnw clean package -DskipTests'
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

                    docker rm -f mysql || true

                    docker run -d \
                    --name mysql \
                    --network app-network \
                    -e MYSQL_ROOT_PASSWORD=root \
                    -e MYSQL_DATABASE=test_db \
                    --health-cmd="mysqladmin ping -h 127.0.0.1 -uroot -proot --silent" \
                    --health-interval=5s \
                    --health-timeout=3s \
                    --health-retries=20 \
                    mysql:8.0

                    for i in $(seq 1 60); do
                        STATUS=$(docker inspect --format='{{.State.Health.Status}}' mysql)

                        if [ "$STATUS" = "healthy" ]; then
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
            docker inspect --format='{{.State.Health.Status}}' mysql

            echo "===== VERIFICATION BACKEND ====="
            docker inspect --format='{{.State.Status}}' backend-app

            if [ "$(docker inspect --format='{{.State.Running}}' backend-app)" != "true" ]; then
                echo "ERREUR : Backend arrêté"
                docker logs backend-app
                exit 1
            fi

            echo "===== LOGS BACKEND ====="
            docker logs backend-app

            echo "DEPLOIEMENT TERMINE !"
        '''
            }
        }
    }
}        
