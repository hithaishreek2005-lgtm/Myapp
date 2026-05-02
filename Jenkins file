pipeline {
    agent any
    tools {
        maven 'Maven_home'
    }
    stages {
        stage('Build') {
            steps {
                dir('C:/Users/Admin/git/repository3/myapp3') {
                    bat 'mvn clean package'
                }
            }
        }
        stage('Archive') {
            steps {
                stage('Archive') {
    steps {
        archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
    }
}
            }
        }
}
}
