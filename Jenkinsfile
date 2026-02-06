pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                echo 'Checking out code from GitHub...'
                git branch: 'main', 
                    url: 'https://github.com/utkarsh125/jenkins-project.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing npm dependencies...'
                sh 'npm install'
            }
        }

        stage('Build TypeScript') {
            steps {
                echo 'Compiling TypeScript...'
                sh 'npm run build'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running Jest tests...'
                sh 'npm test'
            }
        }

        stage('Generate Coverage Report') {
            steps {
                echo 'Generating test coverage report...'
                sh 'npm run test:coverage'
            }
        }
    }

    post {
        success {
            echo '✅ Build Successful! All tests passed.'
        }
        failure {
            echo '❌ Build Failed! Check the logs for errors.'
        }
        always {
            echo 'Cleaning up...'
            cleanWs()
        }
    }
}
