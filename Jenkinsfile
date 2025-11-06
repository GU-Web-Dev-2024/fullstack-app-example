// Declarative Jenkins pipeline to build frontend and backend Docker images
pipeline {
  agent any

  options {
    timestamps()
    ansiColor('xterm')
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  parameters {
    string(name: 'REGISTRY', defaultValue: 'docker.io', description: 'Docker registry (e.g. docker.io)')
    string(name: 'IMAGE_NAMESPACE', defaultValue: 'yourorg', description: 'Registry namespace/org (e.g. your DockerHub username or org)')
    string(name: 'TAG', defaultValue: 'latest', description: 'Image tag to apply')
    credentials(name: 'DOCKER_CREDENTIALS', defaultValue: '', description: 'Credentials ID (username/password) for the Docker registry')
    booleanParam(name: 'PUSH_IMAGES', defaultValue: false, description: 'Push built images to registry')
  }

  environment {
    BACKEND_IMAGE = "${params.REGISTRY}/${params.IMAGE_NAMESPACE}/backend:${params.TAG}"
    FRONTEND_IMAGE = "${params.REGISTRY}/${params.IMAGE_NAMESPACE}/frontend:${params.TAG}"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build Backend Image') {
      steps {
        dir('backend') {
          echo "Building backend image: ${env.BACKEND_IMAGE}"
          sh "docker build -t ${env.BACKEND_IMAGE} ."
        }
      }
    }

    stage('Build Frontend Image') {
      steps {
        dir('frontend') {
          echo "Building frontend image: ${env.FRONTEND_IMAGE}"
          sh "docker build -t ${env.FRONTEND_IMAGE} ."
        }
      }
    }

    stage('Push Images') {
      when {
        expression { return params.PUSH_IMAGES }
      }
      steps {
        withCredentials([usernamePassword(credentialsId: params.DOCKER_CREDENTIALS, usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          script {
            echo "Logging in to ${params.REGISTRY} as ${env.DOCKER_USER}"
            sh "echo \"$DOCKER_PASS\" | docker login ${params.REGISTRY} -u $DOCKER_USER --password-stdin"

            echo "Pushing ${env.BACKEND_IMAGE}"
            sh "docker push ${env.BACKEND_IMAGE}"

            echo "Pushing ${env.FRONTEND_IMAGE}"
            sh "docker push ${env.FRONTEND_IMAGE}"

            sh "docker logout ${params.REGISTRY} || true"
          }
        }
      }
    }
  }

  post {
    always {
      echo 'Build finished — listing images built by this job:'
      sh 'docker images --format "{{.Repository}}:{{.Tag}}\t{{.ID}}\t{{.Size}}" | grep "${params.IMAGE_NAMESPACE}" || true'
      cleanWs()
    }

    success {
      echo "Pipeline succeeded. Built images: ${env.BACKEND_IMAGE}, ${env.FRONTEND_IMAGE}"
    }

    failure {
      echo 'Pipeline failed — check console output for errors.'
    }
  }
}
