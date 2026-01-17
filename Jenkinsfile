pipeline {
    agent any

    tools {
        // Ce nom doit être identique à celui donné dans "Tools"
        maven 'Maven3'
    }

    stages {
        stage('Nettoyage et Compilation') {
            steps {
                echo 'Démarrage du Build Spring Boot avec Maven...'
                sh 'mvn clean package -DskipTests'
            }
        }
        stage('Verification SonarQube') {
            steps {
                echo 'Build réussi ! Prochaine étape : SonarQube.'
            }
        }
    }
}