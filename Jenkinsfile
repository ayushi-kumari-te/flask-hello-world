 
pipeline {
    agent any
 
    options {
        disableConcurrentBuilds()
    }
 
    environment {
        IMAGE = 'ayushi2531/flask-hello-world:v1'
        KUBECONFIG = '/var/jenkins_home/kubeconfig'
        NAMESPACE = 'flask-demo'
        RELEASE = 'flask-hello-world'
    }
 
    stages {
 
        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub source code checked out successfully.'
            }
        }
 
        stage('Check Environment') {
            steps {
                sh '''
                    set -e
 
                    docker version
                    helm version --short
 
                    kubectl --kubeconfig="$KUBECONFIG" get nodes
 
                    test -f Dockerfile
                    test -f flask-hello-world/Chart.yaml
                '''
            }
        }
 
        stage('Pull Docker Image') {
            steps {
                sh '''
                    docker pull "$IMAGE"
                '''
            }
        }
 
        stage('Test Application') {
            steps {
                sh '''
                    set -e
 
                    docker rm -f flask-ci-test || true
 
                    docker run -d \
                      --name flask-ci-test \
                      -p 18080:8080 "$IMAGE"
 
                    SUCCESS=0
 
                    for i in $(seq 1 20); do
                        if curl -fsS http://localhost:18080/; then
                            SUCCESS=1
                            break
                        fi
                        sleep 2
                    done
 
                    if [ "$SUCCESS" -ne 1 ]; then
                        docker logs flask-ci-test
                        exit 1
                    fi
 
                    echo "Flask application test passed."
                '''
            }
        }
 
        stage('Deploy Using Helm') {
            steps {
                sh '''
                    helm upgrade --install "$RELEASE" \
                      ./flask-hello-world \
                      --namespace "$NAMESPACE" \
                      --create-namespace \
                      --set image.repository=ayushi2531/flask-hello-world \
                      --set image.tag=v1 \
                      --kubeconfig="$KUBECONFIG"
                '''
            }
        }
 
        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl --kubeconfig="$KUBECONFIG" \
                      rollout status deployment/"$RELEASE" \
                      -n "$NAMESPACE" \
                      --timeout=120s
 
                    kubectl --kubeconfig="$KUBECONFIG" \
                      get pods,services -n "$NAMESPACE"
                '''
            }
        }
    }
 
    post {
        always {
            sh 'docker rm -f flask-ci-test || true'
        }
 
        success {
            echo 'SUCCESS: Flask application deployed successfully to K3s!'
        }
 
        failure {
            echo 'Pipeline failed. Check the failed stage console output.'
        }
    }
}
 