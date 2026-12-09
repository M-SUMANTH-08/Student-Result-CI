
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:\\Users\\suman\\AppData\\Local\\Programs\\Python\\Python312\\python.exe" -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                bat '"C:\\Users\\suman\\AppData\\Local\\Programs\\Python\\Python312\\python.exe" -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'ALL UNIT TESTS PASSED SUCCESSFULLY!'
        }

        failure {
            echo 'UNIT TESTING FAILED. PLEASE CHECK THE ERRORS.'
        }
    }
}
