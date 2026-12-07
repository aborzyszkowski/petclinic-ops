pipeline {
    agent any
    tools {
        jdk 'Java'
        maven 'Maven'
    }
    stages {
        stage('Initialize') {
            steps {
                bat 'java -version'
                bat 'mvn -version'
            }
        }
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/spring-projects/spring-petclinic.git'
            }
        }
        stage('Build') {
            steps {
                bat '.\\mvnw.cmd clean package'
            }
        }
        stage('Test') {
            steps {
                bat '.\\mvnw.cmd test'
            }
            post {
                always {
                    junit 'target\\surefire-reports\\*.xml'
                }
            }
        }
    }
}
