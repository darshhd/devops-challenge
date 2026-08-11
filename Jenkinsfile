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

        stage('Build & Push Docker Image') {
            steps {
                dir('app') {
                    withCredentials([usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )]) {
                        sh '''
                            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                            docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .
                            docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest
                            docker push ${DOCKER_IMAGE}:${DOCKER_TAG}
                            docker push ${DOCKER_IMAGE}:latest
                        '''
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl apply -f k8s/
                    kubectl set image deployment/backend \
                        backend=${DOCKER_IMAGE}:${DOCKER_TAG}

                    kubectl rollout status deployment/backend --timeout=300s
                '''
            }
        }

        stage('Verify') {
            steps {
                sh '''
                    echo "=== Pods ==="
                    kubectl get pods -l app=backend -o wide
                    echo ""
                    echo "=== Service ==="
                    kubectl get svc backend
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
        }
        failure {
            echo "Pipeline failed."
        }
        always {
            sh 'docker image prune -f || true'
        }
    }
}
