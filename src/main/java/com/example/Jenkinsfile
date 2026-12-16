pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Execute') {
            steps {
                bat 'java -cp target/classes com.example.Addition'
            }
        }
    }
}
