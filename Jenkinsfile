pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t hsharma25/resumeiq-image:latest .'
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                    trivy image --severity HIGH,CRITICAL --exit-code 1 --ignore-unfixed hsharma25/resumeiq-image:latest
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'docker push hsharma25/resumeiq-image:latest'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s/'
            }
        }

        stage('Notify Lambda') {
            steps{
                sh'''
                curl -X POST https://3jbvfuxivuhundigshd4kiqc6i0vygzq.lambda-url.us-east-1.on.aws/
                '''
            }
        }

    }
}