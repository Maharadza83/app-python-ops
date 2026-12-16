pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'hello-world-app'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Maharadza83/app-python.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    docker.build(env.DOCKER_IMAGE)
                }
            }
        }
        stage('Run Docker Container') {
            steps {
                script {
                    docker.image(env.DOCKER_IMAGE).run('-p 5000:5000')
                }
            }
        }
    }
}
