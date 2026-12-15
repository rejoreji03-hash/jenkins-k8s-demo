
pipeline {
    agent any

    environment {
        DOCKER_USER = 'rejoreji'
        IMAGE_NAME = 'fresh-k8s-app'

        K8S_NAMESPACE = 'jenkins-fresh'
        DEPLOYMENT_NAME = 'fresh-app-deployment'
        CONTAINER_NAME = 'fresh-nginx'

        PATH = "C:\\Users\\theed\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"

        KUBECONFIG = 'C:\\Jenkins\\kube\\config'
    }

    stages {

        stage('Verify Environment') {
            steps {
                echo 'Checking Docker and Kubernetes connectivity...'

                bat '''
                    docker --version
                    if errorlevel 1 exit /b 1

                    kubectl version --client
                    if errorlevel 1 exit /b 1

                    echo Checking Kubernetes context...
                    kubectl config current-context
                    if errorlevel 1 exit /b 1

                    echo Checking Kubernetes nodes...
                    kubectl get nodes
                    if errorlevel 1 exit /b 1

                    echo Checking application namespace...
                    kubectl get pods -n %K8S_NAMESPACE%
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'

                bat '''
                    docker build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .
                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Logging in and pushing image to Docker Hub...'

                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        echo %DOCKER_TOKEN% | docker login -u "%DOCKER_USERNAME%" --password-stdin

                        if errorlevel 1 exit /b 1

                        docker push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                        if errorlevel 1 exit /b 1
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo 'Deploying application to Minikube...'

                bat '''
                    kubectl apply -f k8s/deployment.yaml -n %K8S_NAMESPACE%
                    if errorlevel 1 exit /b 1

                    kubectl apply -f k8s/service.yaml -n %K8S_NAMESPACE%
                    if errorlevel 1 exit /b 1

                    kubectl set image deployment/%DEPLOYMENT_NAME% %CONTAINER_NAME%=%DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% -n %K8S_NAMESPACE%
                    if errorlevel 1 exit /b 1

                    kubectl rollout status deployment/%DEPLOYMENT_NAME% -n %K8S_NAMESPACE% --timeout=180s
                    if errorlevel 1 exit /b 1

                    echo Deployment completed!
                    kubectl get pods -n %K8S_NAMESPACE%
                    kubectl get services -n %K8S_NAMESPACE%
                '''
            }
        }
    }

    post {
        always {
            echo 'Cleaning up Docker login...'
            bat(returnStatus: true, script: 'docker logout')
        }

        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check console output.'
        }
    }
}
