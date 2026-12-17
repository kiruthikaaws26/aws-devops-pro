pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'AWS DevOps Pro - GitHub checkout successful!'
            }
        }

        stage('Docker Version') {
            steps {
                bat 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t aws-devops-pro:1.0 .'
            }
        }
    }
}