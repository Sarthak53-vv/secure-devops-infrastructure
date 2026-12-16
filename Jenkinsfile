pipeline {
    agent any

    options {
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t secure-devops-app:${BUILD_NUMBER} application'
            }
        }

        stage('Test Application') {
            steps {
                sh '''
                    docker run -d --name test-app -p 5001:5000 secure-devops-app:${BUILD_NUMBER}
                    sleep 5
                    curl -f http://127.0.0.1:5001/health
                    docker stop test-app
                    docker rm test-app
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker stop secure-devops-container || true
                    docker rm secure-devops-container || true

                    docker run -d \
                    --name secure-devops-container \
                    --restart unless-stopped \
                    -p 5000:5000 \
                    secure-devops-app:${BUILD_NUMBER}
                '''
            }
        }
    }
}
