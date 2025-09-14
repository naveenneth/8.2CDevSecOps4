pipeline {
  agent any

  triggers { pollSCM('H/5 * * * *') } // auto-run every 5 minutes if new commits

  stages {
    stage('Checkout') {
      steps {
        // Jenkins automatically checks out the current repo,
        // no need to hardcode a GitHub URL if Jenkinsfile is inside the repo
        checkout scm
      }
    }
    stage('Install Dependencies') {
      steps {
        sh 'npm install'
      }
    }
    stage('Run Tests') {
      steps {
        sh 'npm test || true' // don’t fail the whole pipeline if tests fail
      }
    }
    stage('Generate Coverage Report') {
      steps {
        sh 'npm run coverage || true' // generates lcov.info if configured
      }
    }
    stage('NPM Audit (Security Scan)') {
      steps {
        sh 'npm audit || true' // prints vulnerabilities
      }
    }
  }

  post {
    always {
      archiveArtifacts artifacts: 'coverage/**,npm-debug.log', allowEmptyArchive: true
    }
  }
}
