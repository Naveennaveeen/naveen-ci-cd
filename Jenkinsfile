pipeline {
    agent any
    stages {
        stage('Build Docker') {
            steps {
                sh 'docker build -t naveen-app .'
            }
        }
        stage('Run Docker') {
            steps {
                sh 'docker run naveen-app'
            }
        }
    }
}
