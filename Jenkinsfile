
pipeline {
    agent any

    environment {
        DOCKER_USER = 'rejoreji'
        IMAGE_NAME = 'jenkins-k8s-demo'
    }

    stages {

        stage('Check Docker') {
            steps {
                bat '''
                    echo Checking Docker installation...
                    where docker
                    docker --version
                    docker info
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '''
                    echo Building Docker image...
                    docker build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .

                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    bat '''
                        echo Logging in to Docker Hub...

                        powershell -NoProfile -NonInteractive -Command "$env:DOCKER_TOKEN | docker login --username $env:DOCKER_USERNAME --password-stdin"

                        if errorlevel 1 exit /b 1

                        echo Pushing Docker image...

                        docker push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%

                        if errorlevel 1 exit /b 1
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat '''
                    echo Checking Kubernetes...

                    kubectl version --client

                    kubectl get nodes

                    echo Updating Kubernetes deployment...

                    kubectl set image deployment/jenkins-demo nginx=%DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%

                    if errorlevel 1 exit /b 1

                    echo Waiting for rollout...

                    kubectl rollout status deployment/jenkins-demo --timeout=180s
                '''
            }
        }
    }

    post {
        always {
            bat '''
                docker logout
                exit /b 0
            '''
        }
    }
}

