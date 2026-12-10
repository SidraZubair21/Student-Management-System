
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }

        stage('Code Linting') {
            steps {
                echo 'Installing Python dependencies'
                sh 'python3 -m pip install -r requirements.txt'

                echo 'Running Flake8 code linting'
                sh 'python3 -m pip install flake8'
                sh 'python3 -m flake8 app.py --statistics'
            }
        }
    }

    post {
        always {
            echo 'Stage 1 pipeline execution completed.'
        }

        success {
            echo 'Code linting passed successfully!'
        }

        failure {
            echo 'Code linting failed. Check the Jenkins console output.'
        }
    }
}
