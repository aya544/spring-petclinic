pipeline {
    agent any
    tools {
        maven 'Maven 3.5.2'
        jdk 'jdk1.8.0_151'
    }
    stages {
        stage('Build') {
            steps { sh 'mvn compile' }
        }
        stage('Test') {
            parallel {
                stage('Tests Unitaires') {
                    steps { sh 'mvn test' }
                    post { success {
                        junit 'target/surefire-reports/**/*.xml'
                    }}
                }
                stage('Couverture de Code') {
                    steps { sh 'mvn cobertura:cobertura' }
                }
                stage('Documentation') {
                    steps { sh 'mvn site -DskipTests' }
                }
            }
        }
        stage('Package') {
            steps { sh 'mvn package -DskipTests' }
        }
        stage('Deploy Nexus') {
            steps { sh 'mvn deploy -DskipTests' }
        }
    }
    post {
        failure {
            emailext (
                subject: "ECHEC BUILD: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Le build a echoue. Voir : ${env.BUILD_URL}",
                to: 'admin@example.com'
            )
        }
    }
}
