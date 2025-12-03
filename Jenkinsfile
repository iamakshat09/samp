pipeline {
  agent { label 'slave2' }   // slave2 label
  stages {
    stage('Checkout & Build') {
      steps {
        checkout scm
        echo "Building develop on slave2"
        sh 'git rev-parse --abbrev-ref HEAD || true'
      }
    }
  }
}
