
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/M-SUMANTH-08/Student-Result-CI.git'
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

    post {
        success {
            echo 'All unit tests passed successfully!'
        }

        failure {
            echo 'Unit testing failed. Please fix the errors.'
        }
    }
}
