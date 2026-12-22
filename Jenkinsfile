```groovy
pipeline {
    agent any

    environment {
        PYTHON = 'C:\\Users\\Aishwarya Y\\AppData\\Local\\Python\\pythoncore-3.15-64\\python.exe'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out GitHub repository'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Checking Python application'
                bat '"%PYTHON%" --version'
                bat '"%PYTHON%" -m py_compile app.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
                bat '"%PYTHON%" -m unittest discover'
            }
        }

        stage('Run Application') {
            steps {
                echo 'Running application'
                bat 'start "" "%PYTHON%" app.py'
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }
        failure {
            echo 'CI Pipeline failed!'
        }
    }
}
```
