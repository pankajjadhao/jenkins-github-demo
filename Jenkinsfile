pipeline {
    agent any

    stages {

        stage('Welcome') {
            steps {
                echo 'Starting CI/CD Pipeline!'
            }
        }

        stage('Checkout') {
            steps {
                echo 'Source code is already checked out from GitHub.'
                sh 'ls -la'
            }
        }

        stage('Test Application') {
            steps {
                sh 'test -f index.html'
                sh "grep -q 'Hello' index.html"
                echo 'Application test passed!'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-demo:2.0 .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh 'docker rm -f jenkins-demo-container || true'
                sh 'docker run -d --name jenkins-demo-container -p 8090:80 jenkins-demo:2.0'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'curl -f http://localhost:8090'
                echo 'Deployment successful!'
            }
        }
    }
}
