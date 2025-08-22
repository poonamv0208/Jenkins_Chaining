pipeline {
    agent any
    
    environment {
        NODE_VERSION = '18'
        NPM_CONFIG_CACHE = '/tmp/.npm'
        DOCKER_IMAGE = 'simple-web-app'
        DOCKER_TAG = 'latest'
    }
    
    options {
        timeout(time: 30, unit: 'MINUTES')
        retry(2)
        timestamps()
        ansiColor('xterm')
    }
    
    triggers {
        pollSCM('H/5 * * * *')  // Poll SCM every 5 minutes
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo '🔄 Checking out source code...'
                checkout scm
                
                script {
                    // Get git information
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                    
                    env.GIT_BRANCH = sh(
                        script: 'git rev-parse --abbrev-ref HEAD',
                        returnStdout: true
                    ).trim()
                    
                    env.BUILD_NUMBER_SHORT = "${env.BITBUCKET_BUILD_NUMBER ?: env.BUILD_NUMBER}"
                    
                    echo "Branch: ${env.GIT_BRANCH}"
                    echo "Commit: ${env.GIT_COMMIT_SHORT}"
                    echo "Build: ${env.BUILD_NUMBER_SHORT}"
                }
            }
        }
        
        stage('Setup Environment') {
            steps {
                echo '🔧 Setting up environment...'
                
                script {
                    // Check if Node.js is available
                    def nodeVersion = sh(
                        script: 'node --version',
                        returnStdout: true
                    ).trim()
                    
                    echo "Node.js version: ${nodeVersion}"
                    
                    // Check if npm is available
                    def npmVersion = sh(
                        script: 'npm --version',
                        returnStdout: true
                    ).trim()
                    
                    echo "npm version: ${npmVersion}"
                }
            }
        }
        
        stage('Install Dependencies') {
            steps {
                echo '📦 Installing dependencies...'
                
                script {
                    // Clean npm cache and install dependencies
                    sh 'npm cache clean --force'
                    sh 'npm ci --prefer-offline --no-audit'
                    
                    // Verify installation
                    def installedPackages = sh(
                        script: 'npm list --depth=0',
                        returnStdout: true
                    ).trim()
                    
                    echo "Installed packages:\n${installedPackages}"
                }
            }
        }
        
        stage('Lint Code') {
            steps {
                echo '🔍 Running code linting...'
                
                script {
                    try {
                        sh 'npm run lint'
                        echo '✅ Linting passed successfully!'
                    } catch (Exception e) {
                        echo '❌ Linting failed!'
                        error 'Code quality check failed. Please fix linting issues.'
                    }
                }
            }
        }
        
        stage('Run Tests') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        echo '🧪 Running unit tests...'
                        
                        script {
                            try {
                                sh 'npm test -- --coverage --watchAll=false'
                                echo '✅ Unit tests passed successfully!'
                                
                                // Publish test results
                                publishTestResults testResultsPattern: 'coverage/lcov.info'
                            } catch (Exception e) {
                                echo '❌ Unit tests failed!'
                                error 'Unit tests failed. Please fix the failing tests.'
                            }
                        }
                    }
                }
                
                stage('Integration Tests') {
                    steps {
                        echo '🔗 Running integration tests...'
                        
                        script {
                            try {
                                // Start the application in background
                                sh 'npm start &'
                                sleep 5
                                
                                // Run integration tests
                                sh 'npm test -- --testPathPattern=integration --watchAll=false'
                                
                                // Stop the application
                                sh 'pkill -f "node app.js" || true'
                                
                                echo '✅ Integration tests passed successfully!'
                            } catch (Exception e) {
                                echo '❌ Integration tests failed!'
                                sh 'pkill -f "node app.js" || true'
                                error 'Integration tests failed. Please fix the failing tests.'
                            }
                        }
                    }
                }
            }
        }
        
        stage('Security Scan') {
            steps {
                echo '🔒 Running security scan...'
                
                script {
                    try {
                        // Run npm audit
                        def auditResult = sh(
                            script: 'npm audit --audit-level moderate',
                            returnStdout: true,
                            returnStatus: true
                        )
                        
                        if (auditResult == 0) {
                            echo '✅ Security scan passed! No vulnerabilities found.'
                        } else {
                            echo '⚠️ Security vulnerabilities found. Please review and fix.'
                            // Don't fail the build for security warnings, just log them
                        }
                    } catch (Exception e) {
                        echo '❌ Security scan failed!'
                        echo "Error: ${e.getMessage()}"
                    }
                }
            }
        }
        
        stage('Build Application') {
            steps {
                echo '🏗️ Building application...'
                
                script {
                    try {
                        sh 'npm run build'
                        
                        // Create build artifacts
                        sh 'mkdir -p dist'
                        sh 'cp -r app.js package.json public tests dist/'
                        sh 'cp -r node_modules dist/'
                        
                        // Create a simple build info file
                        writeFile file: 'dist/build-info.txt', text: """
Build Information:
==================
Build Number: ${env.BUILD_NUMBER_SHORT}
Git Branch: ${env.GIT_BRANCH}
Git Commit: ${env.GIT_COMMIT_SHORT}
Build Time: ${new Date().format("yyyy-MM-dd HH:mm:ss")}
Node Version: ${sh(script: 'node --version', returnStdout: true).trim()}
npm Version: ${sh(script: 'npm --version', returnStdout: true).trim()}
                        """.trim()
                        
                        echo '✅ Build completed successfully!'
                    } catch (Exception e) {
                        echo '❌ Build failed!'
                        error 'Build process failed. Please check the logs.'
                    }
                }
            }
        }
        
        stage('Docker Build') {
            when {
                anyOf {
                    branch 'main'
                    branch 'master'
                    branch 'develop'
                }
            }
            steps {
                echo '🐳 Building Docker image...'
                
                script {
                    try {
                        // Create Dockerfile if it doesn't exist
                        writeFile file: 'Dockerfile', text: '''
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1

CMD ["npm", "start"]
                        '''.trim()
                        
                        // Build Docker image
                        sh "docker build -t ${env.DOCKER_IMAGE}:${env.DOCKER_TAG} ."
                        sh "docker tag ${env.DOCKER_IMAGE}:${env.DOCKER_TAG} ${env.DOCKER_IMAGE}:${env.GIT_COMMIT_SHORT}"
                        
                        echo '✅ Docker image built successfully!'
                    } catch (Exception e) {
                        echo '❌ Docker build failed!'
                        echo "Error: ${e.getMessage()}"
                        // Don't fail the build for Docker issues
                    }
                }
            }
        }
        
        stage('Deploy to Staging') {
            when {
                anyOf {
                    branch 'develop'
                    branch 'staging'
                }
            }
            steps {
                echo '🚀 Deploying to staging environment...'
                
                script {
                    try {
                        // Simulate deployment to staging
                        echo "Deploying version ${env.GIT_COMMIT_SHORT} to staging..."
                        
                        // Here you would add your actual deployment logic
                        // For example: kubectl apply, docker-compose up, etc.
                        
                        echo '✅ Staging deployment completed!'
                    } catch (Exception e) {
                        echo '❌ Staging deployment failed!'
                        error 'Staging deployment failed. Please check the logs.'
                    }
                }
            }
        }
        
        stage('Deploy to Production') {
            when {
                anyOf {
                    branch 'main'
                    branch 'master'
                }
            }
            steps {
                echo '🚀 Deploying to production environment...'
                
                script {
                    try {
                        // Simulate production deployment
                        echo "Deploying version ${env.GIT_COMMIT_SHORT} to production..."
                        
                        // Here you would add your actual production deployment logic
                        // For example: kubectl apply, docker-compose up, etc.
                        
                        echo '✅ Production deployment completed!'
                        
                        // Send notification (example)
                        echo "🎉 Successfully deployed ${env.DOCKER_IMAGE}:${env.GIT_COMMIT_SHORT} to production!"
                    } catch (Exception e) {
                        echo '❌ Production deployment failed!'
                        error 'Production deployment failed. Please check the logs immediately!'
                    }
                }
            }
        }
    }
    
    post {
        always {
            echo '🧹 Cleaning up workspace...'
            
            script {
                // Clean up Docker images (optional)
                try {
                    sh 'docker system prune -f || true'
                } catch (Exception e) {
                    echo "Docker cleanup failed: ${e.getMessage()}"
                }
                
                // Clean up npm cache
                try {
                    sh 'npm cache clean --force || true'
                } catch (Exception e) {
                    echo "npm cleanup failed: ${e.getMessage()}"
                }
            }
        }
        
        success {
            echo '🎉 Pipeline completed successfully!'
            
            script {
                // Archive build artifacts
                archiveArtifacts artifacts: 'dist/**/*', fingerprint: true
                
                // Publish test coverage report
                publishCoverage adapters: [lcovAdapter('coverage/lcov.info')]
                
                // Send success notification
                echo "✅ Build #${env.BUILD_NUMBER_SHORT} completed successfully!"
                echo "Branch: ${env.GIT_BRANCH}"
                echo "Commit: ${env.GIT_COMMIT_SHORT}"
            }
        }
        
        failure {
            echo '❌ Pipeline failed!'
            
            script {
                // Send failure notification
                echo "❌ Build #${env.BUILD_NUMBER_SHORT} failed!"
                echo "Branch: ${env.GIT_BRANCH}"
                echo "Commit: ${env.GIT_COMMIT_SHORT}"
                
                // You can add email notifications, Slack notifications, etc. here
            }
        }
        
        unstable {
            echo '⚠️ Pipeline is unstable!'
        }
        
        aborted {
            echo '⏹️ Pipeline was aborted!'
        }
    }
}
