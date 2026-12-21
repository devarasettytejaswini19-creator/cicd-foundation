pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-2'
        ECR_REPO   = 'cicd-foundation'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Code checked out from GitHub'
            }
        }
        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'ls -la'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }
        stage('Terraform Compliance') {
            steps {
                sh '/opt/checkov/bin/checkov -d terraform --framework terraform --baseline terraform/.checkov.baseline --compact --quiet'
            }
        }
        stage('Secret Scan') {
            steps {
                sh 'gitleaks git --redact --no-banner .'
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t cicd-foundation:${BUILD_NUMBER} -t cicd-foundation:latest .'
                sh 'docker images cicd-foundation'
            }
        }
        stage('Image Scan') {
            steps {
                sh 'TMPDIR=/var/tmp trivy image --scanners vuln --severity CRITICAL --ignore-unfixed --parallel 1 --exit-code 1 cicd-foundation:${BUILD_NUMBER}'
            }
        }
        stage('Push to ECR') {
            steps {
                sh '''
                    ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
                    REGISTRY=$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
                    aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $REGISTRY
                    docker tag cicd-foundation:${BUILD_NUMBER} $REGISTRY/$ECR_REPO:${BUILD_NUMBER}
                    docker tag cicd-foundation:latest $REGISTRY/$ECR_REPO:latest
                    docker push $REGISTRY/$ECR_REPO:${BUILD_NUMBER}
                    docker push $REGISTRY/$ECR_REPO:latest
                '''
            }
        }
    }

    post {
        success { echo 'Pipeline completed successfully' }
        failure { echo 'Pipeline failed' }
    }
}
