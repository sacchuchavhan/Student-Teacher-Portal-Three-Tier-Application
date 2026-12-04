
cat > Jenkinsfile <<'EOF'
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKER_BUILDKIT = '1'
        BACKEND_IMAGE = 'sacchuchavhan2004/student-teacher-backend:latest'
        FRONTEND_IMAGE = 'sacchuchavhan2004/student-teacher-frontend:latest'
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Backend') {
            steps {
                sh '''
                    docker build \
                    -t "$BACKEND_IMAGE" \
                    ./backend
                '''
            }
        }

        stage('Build Frontend') {
            steps {
                sh '''
                    docker build \
                    --build-arg REACT_APP_API_BASE_URL= \
                    -t "$FRONTEND_IMAGE" \
                    ./frontend
                '''
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASSWORD" | docker login \
                        -u "$DOCKER_USERNAME" --password-stdin

                        docker push "$BACKEND_IMAGE"
                        docker push "$FRONTEND_IMAGE"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker compose pull backend frontend
                    docker compose up -d --no-build
                '''
            }
        }
    }
}
EOF
