pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo "Checking out code from ${env.BRANCH_NAME}"
            }
        }

        stage('Build') {
            steps {
                echo "Building ${env.BRANCH_NAME}"
            }
        }

        stage('Test') {
            steps {
                echo "Testing ${env.BRANCH_NAME}"
            }
        }

    }
}