pipeline {
    agent any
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
    }
    post {
        failure {
            echo "Build echoue !"
        }
    }
}
