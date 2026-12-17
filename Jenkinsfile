
pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-southeast-2'
        ECR_REPO = '474444829830.dkr.ecr.ap-southeast-2.amazonaws.com/aws-devops-pro'
        IMAGE_TAG = '1.0'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'GitHub checkout successful!'
            }
        }

        stage('Docker Version') {
            steps {
                bat 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t aws-devops-pro:%IMAGE_TAG% .'
            }
        }

        stage('AWS ECR Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'aws-ecr-credentials',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    bat '''
                    set AWS_DEFAULT_REGION=%AWS_REGION%
                    aws ecr get-login-password --region %AWS_REGION% | docker login --username AWS --password-stdin 474444829830.dkr.ecr.ap-southeast-2.amazonaws.com
                    '''
                }
            }
        }

        stage('Tag and Push to ECR') {
            steps {
                bat '''
                docker tag aws-devops-pro:%IMAGE_TAG% %ECR_REPO%:%IMAGE_TAG%
                docker push %ECR_REPO%:%IMAGE_TAG%
                '''
            }
        }
    }
}
