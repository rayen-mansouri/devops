
pipeline {
    agent any

    stages {
        stage('Initialisation') {
            steps {
                echo 'Bienvenue dans mon pipeline Jenkins!'
                sh 'date'
            }
        }

        stage('Verification systeme') {
            steps {
                sh 'whoami'
                sh 'java -version'
                sh 'mvn -version'
                sh 'git --version'
            }
        }

        stage('Test script') {
            steps {
                echo 'Testing shell commands'
                sh 'uname -a'
                sh 'df -h'
            }
        }
    }
}
