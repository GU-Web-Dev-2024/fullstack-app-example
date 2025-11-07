// Declarative Jenkins pipeline to build and secure frontend and backend Docker images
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
    string(name: 'TAG', defaultValue: '', description: 'Image tag to apply (defaults to branch name-commit SHA)')
    credentials(name: 'DOCKER_CREDENTIALS', defaultValue: 'docker-hub-creds', description: 'Credentials ID for Docker registry')
    booleanParam(name: 'PUSH_IMAGES', defaultValue: false, description: 'Push built images to registry')
  }

  environment {
    GIT_COMMIT_SHORT = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
    GIT_BRANCH_NAME = sh(script: "git rev-parse --abbrev-ref HEAD", returnStdout: true).trim()
    IMAGE_TAG = params.TAG ?: "${GIT_BRANCH_NAME}-${GIT_COMMIT_SHORT}"
    BACKEND_IMAGE = "${params.REGISTRY}/${params.IMAGE_NAMESPACE}/backend:${IMAGE_TAG}"
    FRONTEND_IMAGE = "${params.REGISTRY}/${params.IMAGE_NAMESPACE}/frontend:${IMAGE_TAG}"
    DOCKER_BUILDKIT = '1'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Security Scan - Dependencies') {
      parallel {
        stage('Backend npm audit') {
          steps {
            dir('backend') {
              sh 'npm audit --json || true'
            }
          }
        }
        stage('Frontend npm audit') {
          steps {
            dir('frontend') {
              sh 'npm audit --json || true'
            }
          }
        }
      }
    }

    stage('Build and Scan Images') {
      parallel {
        stage('Backend') {
          steps {
            dir('backend') {
              script {
                // Build with Docker Pipeline plugin
                def backendImage = docker.build(env.BACKEND_IMAGE, '--build-arg BUILDKIT_INLINE_CACHE=1 .')
                
                // Run Trivy scanner
                sh """
                  docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                    aquasec/trivy:latest image ${env.BACKEND_IMAGE} \
                    --severity HIGH,CRITICAL
                """
                
                // Run Dockerfile linter
                sh """
                  docker run --rm -i hadolint/hadolint < Dockerfile
                """
              }
            }
          }
        }
        
        stage('Frontend') {
          steps {
            dir('frontend') {
              script {
                // Build with Docker Pipeline plugin
                def frontendImage = docker.build(env.FRONTEND_IMAGE, '--build-arg BUILDKIT_INLINE_CACHE=1 .')
                
                // Run Trivy scanner
                sh """
                  docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                    aquasec/trivy:latest image ${env.FRONTEND_IMAGE} \
                    --severity HIGH,CRITICAL
                """
                
                // Run Dockerfile linter
                sh """
                  docker run --rm -i hadolint/hadolint < Dockerfile
                """
              }
            }
          }
        }
      }
    }
    
    stage('Test Containers') {
      steps {
        script {
          // Start containers
          sh 'docker compose up -d'
          
          // Wait for services and test endpoints
          sh '''
            timeout 30 bash -c 'until curl -s http://localhost:5001/api/project; do sleep 2; done'
            timeout 30 bash -c 'until curl -s http://localhost:3000; do sleep 2; done'
          '''
          
          // Run integration tests here if you have them
          
          // Stop containers
          sh 'docker compose down'
        }
      }
    }

    stage('Push Images') {
      when {
        expression { return params.PUSH_IMAGES }
      }
      steps {
        script {
          docker.withRegistry("https://${params.REGISTRY}", params.DOCKER_CREDENTIALS) {
            // Push both images
            docker.image(env.BACKEND_IMAGE).push()
            docker.image(env.FRONTEND_IMAGE).push()
            
            // Tag as latest if on main/master branch
            if (env.GIT_BRANCH_NAME in ['master', 'main']) {
              docker.image(env.BACKEND_IMAGE).push('latest')
              docker.image(env.FRONTEND_IMAGE).push('latest')
            }
          }
        }
      }
    }
  }

  post {
    always {
      script {
        // Archive security scan reports
        archiveArtifacts artifacts: '**/npm-audit.json,**/trivy-*.json', allowEmptyArchive: true
        
        // Clean up containers and images
        sh '''
          docker compose down --volumes --remove-orphans || true
          docker image rm ${BACKEND_IMAGE} ${FRONTEND_IMAGE} || true
        '''
        
        // Workspace cleanup
        cleanWs()
      }
    }

    success {
      echo """
        Pipeline succeeded!
        Images built and scanned:
        - ${env.BACKEND_IMAGE}
        - ${env.FRONTEND_IMAGE}
        
        Security scans completed - check artifacts for detailed reports
      """
    }

    failure {
      echo """
        Pipeline failed!
        
        Common fixes:
        1. Check security scan results in artifacts
        2. Review Dockerfile best practices (hadolint)
        3. Update dependencies with known vulnerabilities
        4. Verify container connectivity in test stage
        
        See console output for detailed error messages
      """
    }
  }
}
