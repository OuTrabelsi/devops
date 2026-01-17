pipeline {
    agent any

    stages {
        stage('Nettoyage et Compilation') {
            steps {
                echo 'Démarrage du Build Spring Boot sur Linux...'
                // Utilise 'sh' pour Linux au lieu de 'bat'
                sh 'mvn clean package -DskipTests'
            }
        }
        stage('Verification SonarQube') {
            steps {
                echo 'En attente de configuration SonarQube...'
            }
        }
    }
}