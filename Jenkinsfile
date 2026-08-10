pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "darshhd/devops-challenge-app"
        DOCKER_TAG   = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('app') {
                    script {
                        // Try to use minikube docker-env, fallback to normal docker
                        sh '''
                            if command -v minikube >/dev/null 2>&1; then
                                eval $(minikube -p minikube docker-env)
                            fi

                            docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .
                            docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest
                        '''
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl set image deployment/backend \
                        backend=${DOCKER_IMAGE}:${DOCKER_TAG} --record || \
                    kubectl apply -f k8s/

                    kubectl rollout status deployment/backend --timeout=120s
                '''
            }
        }
    }
}
