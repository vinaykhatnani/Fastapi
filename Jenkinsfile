pipeline {
    agent any

    stages {

        stage('Clone Repo') {
            steps {
                git branch: 'main', url: 'https://github.com/vinaykhatnani/Fastapi.git'
            }
        }

        stage('Clean Old Containers') {
            steps {
                sh '''
                docker rm -f $(docker ps -aq) || true
                '''
            }
        }

        stage('Deploy FastAPI') {
            steps {
                sh '''
                docker-compose down || true
                docker-compose up -d --build
                '''
            }
        }

        stage('Start Monitoring') {
            steps {
                sh '''
                docker-compose -f monitoring.yml up -d
                '''
            }
        }

    }
}
