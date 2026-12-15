pipeline {
  agent { label 'kubectl' }
  triggers { pollSCM('H/10 * * * *') }
  stages {
    stage('Deploy')  { steps { sh 'microk8s kubectl apply -f k8s/' } }
    stage('Rollout') { steps { sh 'microk8s kubectl rollout status deployment/web --timeout=180s' } }
  }
}
