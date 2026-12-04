pipeline {
    agent any

    environment {
        DOCKER_USER = "sacchuchavhan2004"
        BACKEND_IMAGE = "sacchuchavhan2004/student-teacher-backend:latest"
        FRONTEND_IMAGE = "sacchuchavhan2004/student-teacher-frontend:latest"
    }

    stages {

        stage('Git Clone') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/AmanPathak-DevOps/Student-Teacher-Portal-Three-Tier-Application.git'
            }
        }

        stage('Build Backend') {
            steps {
                sh 'docker build -t $BACKEND_IMAGE ./backend'
            }
        }

        stage('Build Frontend') {
            steps {
                sh 'docker build --build-arg REACT_APP_API_BASE_URL= -t $FRONTEND_IMAGE ./frontend'
            }
        }

        stage('Docker Hub Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
                    '''
                }
            }
        }

        stage('Push Images') {
            steps {
                sh '''
                    docker push $BACKEND_IMAGE
                    docker push $FRONTEND_IMAGE
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker compose down
                    docker compose pull
                    docker compose up -d
                '''
            }
        }
    }
}
