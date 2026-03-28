pipeline {
    agent any

    environment {
        AWS_ACCOUNT_ID = '655790569769'
        AWS_REGION     = 'ap-south-1'
        ECR_REGISTRY   = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        IMAGE_VOTE     = 'voting-app-vote'
        IMAGE_RESULT   = 'voting-app-result'
        IMAGE_WORKER   = 'voting-app-worker'
        EKS_CLUSTER    = 'voting-app-cluster'
        K8S_NAMESPACE  = 'voting-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Login to ECR') {
            steps {
                sh """
                    aws ecr get-login-password --region ${AWS_REGION} | \
                    docker login --username AWS --password-stdin ${ECR_REGISTRY}
                """
            }
        }

        stage('Build Docker Images') {
            parallel {
                stage('Build Vote') {
                    steps {
                        dir('vote') {
                            sh "docker build -t ${ECR_REGISTRY}/${IMAGE_VOTE}:${BUILD_NUMBER} -t ${ECR_REGISTRY}/${IMAGE_VOTE}:latest ."
                        }
                    }
                }
                stage('Build Result') {
                    steps {
                        dir('result') {
                            sh "docker build -t ${ECR_REGISTRY}/${IMAGE_RESULT}:${BUILD_NUMBER} -t ${ECR_REGISTRY}/${IMAGE_RESULT}:latest ."
                        }
                    }
                }
                stage('Build Worker') {
                    steps {
                        dir('worker') {
                            sh "docker build -t ${ECR_REGISTRY}/${IMAGE_WORKER}:${BUILD_NUMBER} -t ${ECR_REGISTRY}/${IMAGE_WORKER}:latest ."
                        }
                    }
                }
            }
        }

        stage('Push Images to ECR') {
            steps {
                sh "docker push ${ECR_REGISTRY}/${IMAGE_VOTE}:${BUILD_NUMBER}"
                sh "docker push ${ECR_REGISTRY}/${IMAGE_VOTE}:latest"
                sh "docker push ${ECR_REGISTRY}/${IMAGE_RESULT}:${BUILD_NUMBER}"
                sh "docker push ${ECR_REGISTRY}/${IMAGE_RESULT}:latest"
                sh "docker push ${ECR_REGISTRY}/${IMAGE_WORKER}:${BUILD_NUMBER}"
                sh "docker push ${ECR_REGISTRY}/${IMAGE_WORKER}:latest"
            }
        }

        stage('Update kubeconfig') {
            steps {
                sh "aws eks update-kubeconfig --name ${EKS_CLUSTER} --region ${AWS_REGION}"
            }
        }

        stage('Deploy to EKS') {
            steps {
                // Update image tags in deployment files
                sh """
                    sed -i 's|<AWS_ACCOUNT_ID>|${AWS_ACCOUNT_ID}|g' k8s/vote-deployment.yaml k8s/result-deployment.yaml k8s/worker-deployment.yaml
                    sed -i 's|<REGION>|${AWS_REGION}|g' k8s/vote-deployment.yaml k8s/result-deployment.yaml k8s/worker-deployment.yaml
                    sed -i 's|latest|${BUILD_NUMBER}|g' k8s/vote-deployment.yaml k8s/result-deployment.yaml k8s/worker-deployment.yaml
                """

                // Apply all Kubernetes manifests
                sh "kubectl apply -f k8s/namespace.yaml"
                sh "kubectl apply -f k8s/configmap.yaml"
                // secret.yaml is applied manually (not in git for security)
                sh "kubectl apply -f k8s/redis-deployment.yaml"
                sh "kubectl apply -f k8s/vote-deployment.yaml"
                sh "kubectl apply -f k8s/result-deployment.yaml"
                sh "kubectl apply -f k8s/worker-deployment.yaml"
                sh "kubectl apply -f k8s/nginx-deployment.yaml"
            }
        }

        stage('Verify Deployment') {
            steps {
                sh """
                    echo "Waiting for deployments to be ready..."
                    kubectl rollout status deployment/redis -n ${K8S_NAMESPACE} --timeout=120s
                    kubectl rollout status deployment/vote -n ${K8S_NAMESPACE} --timeout=120s
                    kubectl rollout status deployment/result -n ${K8S_NAMESPACE} --timeout=120s
                    kubectl rollout status deployment/worker -n ${K8S_NAMESPACE} --timeout=120s
                    kubectl rollout status deployment/nginx -n ${K8S_NAMESPACE} --timeout=120s
                    echo ""
                    echo "=== Pod Status ==="
                    kubectl get pods -n ${K8S_NAMESPACE}
                    echo ""
                    echo "=== Services ==="
                    kubectl get svc -n ${K8S_NAMESPACE}
                    echo ""
                    echo "=== External URL ==="
                    kubectl get svc nginx-service -n ${K8S_NAMESPACE} -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
                    echo ""
                """
            }
        }
    }

    post {
        always {
            sh 'docker system prune -f || true'
        }
        success {
            echo 'Pipeline succeeded! Application deployed to EKS.'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}