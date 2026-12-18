pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Unit test') {
      steps {
        sh '''docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD":/app -w /app node:24-alpine sh -c "npm install && npm test"'''
      }
    }
    stage('Build image') {
      steps { sh "docker build -t myapp:${BUILD_NUMBER} ." }
    }
    stage('Deploy target (systemd)') {
      steps {
        sh '''
scp index.js package.json myapp.service laborant@target:/tmp/
ssh laborant@target 'sudo mkdir -p /opt/myapp && sudo cp /tmp/index.js /tmp/package.json /opt/myapp/ && cd /opt/myapp && sudo npm install --omit=dev && sudo cp /tmp/myapp.service /etc/systemd/system/myapp.service && sudo systemctl daemon-reload && sudo systemctl enable myapp && sudo systemctl restart myapp'
'''
      }
    }
    stage('Deploy docker') {
      steps {
        sh """
docker save myapp:${BUILD_NUMBER} | ssh laborant@docker docker load
ssh laborant@docker 'docker rm -f myapp || true; docker run -d --name myapp --restart always -p 4444:4444 myapp:${BUILD_NUMBER}'
"""
      }
    }
    stage('Deploy kubernetes') {
      steps {
        sh """
docker save myapp:${BUILD_NUMBER} | ssh laborant@kubernetes 'sudo k3s ctr images import -'
sed -i "s/IMAGE_TAG/${BUILD_NUMBER}/" k8s.yaml
kubectl apply -f k8s.yaml
kubectl rollout status deployment/myapp --timeout=120s
"""
      }
    }
  }
}
