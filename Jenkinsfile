
pipeline {
    agent any

    environment {
        IMAGE_NAME = "flask-cicd-app"
        CONTAINER_NAME = "flask-prod"
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building Docker image for Flask app...'
                sh "docker build -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Test') {
            steps {
                echo 'Running automated pytest unit tests...'
                sh 'pytest test_app.py'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Flask application on port 5000...'
                sh """
                    docker stop ${CONTAINER_NAME} || true
                    docker rm ${CONTAINER_NAME} || true
                    docker run -d --name ${CONTAINER_NAME} -p 5000:5000 ${IMAGE_NAME}:latest
                """
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded! Flask app is live on port 5000.'
        }
        failure {
            echo 'Pipeline failed! Deployment was skipped.'
        }
    }
}