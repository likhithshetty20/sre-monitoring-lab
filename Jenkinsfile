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

        stage('Tag Docker Image') {
            steps {
                sh 'docker tag flask-app:v1 likhith2/flask-app:v1'
            }
        } 
        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                credentialsId: 'dockerhub',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_PASS'
            )]) {
                 sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                }
            }
        }  

        stage('Push Docker Image') {
            steps {
                sh 'docker push likhith2/flask-app:v1'
            }
        }  

        stage('Check Kubernetes') {
            steps {
                sh 'kubectl get nodes'
            }
        }  

        stage('Verify') {
            steps {
                sh 'docker images'
            }
        }
    }
}