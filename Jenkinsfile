// Bloc racine qui définit le Pipeline Jenkins déclaratif
pipeline {
    // Exécute le pipeline sur n'importe quel agent disponible
    agent any

    // Injecte les identifiants Nexus enregistrés dans Jenkins (ID : nexus-credentials)
    // Crée automatiquement les variables d'environnement NEXUS_CREDS_USR et NEXUS_CREDS_PSW
    environment {
        NEXUS_CREDS = credentials('nexus-credentials')
    }

    // Liste des étapes séquentielles du workflow CI
    stages {

        // Étape 1 : Récupérer le code source depuis GitHub
        stage('Clonage') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/KhadijaOuf/TP-simulation-Jenkins.git'
            }
        }

        // Étape 2 : Vérifier l'installation de Python et pip
        stage('Vérification Python') {
            steps {
                bat 'python --version'
                bat 'python -m pip --version'
            }
        }

        // Étape 3 : Installer pytest et pylint depuis requirements.txt
        stage('Installation des dépendances') {
            steps {
                bat 'python -m pip install -r requirements.txt'
            }
        }

        // Étape 4 : Analyse statique de la qualité du code avec Pylint
        stage('Analyse qualité code - Pylint') {
            steps {
                // Pylint vérifie les conventions PEP8 et détecte les erreurs dans calculator.py
                // L'opérateur "|| exit /b 0" force un code de retour 0 (succès) même si la note est < 10/10,
                // afin d'éviter que Jenkins ne bloque la suite du pipeline sur un simple avertissement de style.
                bat 'python -m pylint calculator.py || exit /b 0'
            }
        }

        // Étape 5 : Exécuter les tests unitaires avec pytest
        stage('Tests unitaires') {
            steps {
                bat 'python -m pytest'
            }
        }

        // Étape 6 : Empaqueter l'application validée dans une archive Release.zip
        stage("Création de l'artefact") {
            steps {
                bat '''
                    if exist Release rmdir /S /Q Release
                    mkdir Release
                    copy calculator.py Release
                    copy test_calculator.py Release
                    copy requirements.txt Release
                    powershell Compress-Archive -Path Release\\* -DestinationPath Release.zip -Force
                '''
            }
        }

        // Étape 7 : Publier l'archive Release.zip dans Nexus Repository de façon sécurisée
        stage("Publication de l'artefact") {
            steps {
                // Les triples guillemets doubles """ permettent d'injecter les variables d'environnement
                bat """
                    curl -v -u ${NEXUS_CREDS_USR}:${NEXUS_CREDS_PSW} --upload-file Release.zip http://localhost:8081/repository/python-release/Release.zip
                """
            }
        }
    }

    // Actions exécutées automatiquement après la fin des étapes
    post {
        always {
            echo 'Pipeline terminé'
        }
        success {
            echo 'BUILD SUCCESS'
        }
        failure {
            echo 'BUILD FAILED'
        }
    }
}