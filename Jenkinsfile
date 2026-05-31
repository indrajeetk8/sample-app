pipeline {
    agent any

    environment {
        APP_NAME = 'sample-app'
        PYTHON = 'python3'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup') {
            steps {
                sh '''
                    $PYTHON -m venv .venv
                    . .venv/bin/activate
                    pip install --upgrade pip
                    if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    . .venv/bin/activate
                    pip install pytest
                    pytest -q --junitxml=test-results.xml
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'test-results.xml', fingerprint: true
            junit 'test-results.xml'
        }
        success {
            echo 'Build and tests passed!'
        }
        failure {
            echo 'Build failed. Check console output.'
        }
    }
}
