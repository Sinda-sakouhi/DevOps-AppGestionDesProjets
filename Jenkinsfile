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
                    sh './mvnw compile'
                }
            }
        }
    }
}
    
