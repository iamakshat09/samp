pipeline {
  agent { label 'slave1' }   // slave1 label
  stages {
    stage('Checkout & Build') {
      steps {
        checkout scm
        echo "Building develop on slave1"
        sh 'git rev-parse --abbrev-ref HEAD || true'
      }
    }
  }
}
