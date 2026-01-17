pipeline {
    agent any

    stages {
        stage('Nettoyage et Compilation') {
            steps {
                echo 'Démarrage du Build Spring Boot...'
                // Sur Windows, on utilise 'bat'. On saute les tests pour l'instant pour valider le flux.
                bat 'mvn clean package -DskipTests'
            }
        }
        stage('Verification SonarQube') {
            steps {
                echo 'Ici nous ajouterons la commande SonarQube plus tard.'
            }
        }
    }
}