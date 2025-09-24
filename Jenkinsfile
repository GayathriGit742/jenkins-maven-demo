pipeline {
  agent any

  environment {
    DOCKER_IMAGE = "YOUR_DOCKERHUB_USERNAME/jenkins-demo"
    REGISTRY_CREDENTIALS = "dockerhub-credentials"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build (Maven)') {
      steps {
        sh 'mvn -B -DskipTests=false clean package'
      }
    }

    stage('Test') {
      steps {
        sh 'mvn test'
      }
    }

    stage('Docker Build & Push') {
      steps {
        script {
          def img = docker.build("${env.DOCKER_IMAGE}:${env.BUILD_NUMBER}")
          docker.withRegistry('https://index.docker.io/v1/', "${env.REGISTRY_CREDENTIALS}") {
            img.push()
            img.push("latest")
          }
        }
      }
    }

    stage('Deploy') {
      steps {
        sh '''
          docker stop jenkins-demo || true
          docker rm jenkins-demo || true
          docker run -d --name jenkins-demo -p 8080:8080 ${DOCKER_IMAGE}:latest
        '''
      }
    }
  }

  post {
    success { echo "✅ Pipeline finished" }
    failure { echo "❌ Pipeline failed" }
  }
}
