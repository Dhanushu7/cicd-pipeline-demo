pipeline {
    agent any

    environment {
        AWS_REGION     = 'ap-south-1'
        AWS_ACCOUNT_ID = '564766583079'
        ECR_REPO       = 'cicd-pipeline-demo'
        IMAGE_TAG      = "${env.BUILD_NUMBER}"
        ECR_URI        = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${ECR_REPO}:${IMAGE_TAG} ."
            }
        }

        stage('Test / Health Check') {
            steps {
                script {
                    sh "docker run -d --name test-${IMAGE_TAG} -p 5001:5000 ${ECR_REPO}:${IMAGE_TAG}"
                    sh "sleep 5"
                    sh "curl --fail http://localhost:5001/health"
                }
            }
            post {
                always {
                    sh "docker rm -f test-${IMAGE_TAG} || true"
                }
            }
        }

        stage('Push to ECR') {
            steps {
                sh """
                    aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_URI}
                    docker tag ${ECR_REPO}:${IMAGE_TAG} ${ECR_URI}:${IMAGE_TAG}
                    docker tag ${ECR_REPO}:${IMAGE_TAG} ${ECR_URI}:latest
                    docker push ${ECR_URI}:${IMAGE_TAG}
                    docker push ${ECR_URI}:latest
                """
            }
        }

        stage('Deploy') {
            steps {
                sh """
                    aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_URI}
                    docker pull ${ECR_URI}:latest
                    docker rm -f cicd-app || true
                    docker run -d --name cicd-app -p 80:5000 --restart unless-stopped ${ECR_URI}:latest
                """
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded — build #${IMAGE_TAG} deployed."
        }
        failure {
            echo "Pipeline failed — check the stage logs above."
        }
    }
}
