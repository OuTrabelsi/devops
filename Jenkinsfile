pipeline {
    agent any

    tools {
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
                echo 'Analyse du projet avec SonarQube...'
                withSonarQubeEnv('SonarQube') {
                    sh '''
                    mvn sonar:sonar \
                      -Dsonar.projectKey=springboot-demo \
                      -Dsonar.projectName="Spring Boot Demo" \
                      -Dsonar.host.url=http://localhost:9000
                    '''
                }
            }
        }
    }
}
