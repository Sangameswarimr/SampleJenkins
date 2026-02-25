pipeline {
    agent any

    stages {
        stage('Clone Code') {
            steps {
                echo 'Cloning repository...'
            }
        }

        stage('Build') {
            steps {
                echo 'Compiling Java file...'
                bat 'javac MaxAndMini.java'   // Use 'sh' for Linux
            }
        }

        stage('Run') {
            steps {
                echo 'Running program...'
                bat 'java MaxAndMini.java'   // Use 'sh' for Linux
            }
        }
    }
}