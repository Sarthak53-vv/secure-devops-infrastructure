pipeline {
    agent any

environment {
    LANG = 'C.UTF-8'
    LC_ALL = 'C.UTF-8'
}
    options {
        timestamps()
    }

    stages {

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

        stage('Deploy using Ansible') {
            steps {
                sh '''
                    ansible-playbook \
                    -i /home/project/Secure-DevOps-Project/ansible/inventory.ini \
                    /home/project/Secure-DevOps-Project/ansible/deploy.yml \
                    -e "app_image=secure-devops-app:${BUILD_NUMBER}"
                '''
            }
        }
    }
}
