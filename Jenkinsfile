pipeline {
    agent any

    environment {
        CONTAINER_NAME = 'nestjs-app'
        IMAGE_NAME = 'nestjs-app-image'
        EMAIL = 'debnathakash2004@gmail.com'
        PORT = '3000'
    }

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/Akash007AD/CICD-using-Jenkins-Docker-.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t ${IMAGE_NAME} ."
                }
            }
        }

        stage('Stop and Remove Existing Container') {
            steps {
                script {
                    sh "docker stop ${CONTAINER_NAME} || true"
                    sh "docker rm ${CONTAINER_NAME} || true"
                }
            }
        }

        stage('Run Docker Container') {
            steps {
                script {
                    sh "docker run -d -p ${PORT}:${PORT} --name ${CONTAINER_NAME} ${IMAGE_NAME}"
                }
            }
        }

        stage('Send Email Notification') {
            steps {
                script {
                    emailext(
                        subject: "Deployment Successful: ${IMAGE_NAME}",
                        body: "The Docker container ${CONTAINER_NAME} has been successfully deployed and is running on port http://3.110.152.194:${PORT}/",
                        to: "${EMAIL}"
                    )
                }
            }
        }

    }
}