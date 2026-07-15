pipeline{
    agent any

    stages {
        
        stage('checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flask-app:v1 .'
            }
        }

        stage('Stop Old Container') {
            steps{
                sh 'docker stop flask-container || true'

                sh 'docker rm flask-container || true'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 5000:5000 --name flask-container flask-app:v1'
            }
        }

        stage('Verify') {
            steps {
                sh 'docker ps'
            }
        }
    }
}