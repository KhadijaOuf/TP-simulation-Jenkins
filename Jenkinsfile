// Bloc racine qui définit un Pipeline Jenkins déclaratif
pipeline {
    // Exécute le pipeline sur n'importe quel agent (machine) disponible
    agent any

    // Liste des étapes séquentielles du workflow CI (Intégration Continue)
    stages {

        // Étape 1 : Récupérer le code source depuis le dépôt GitHub
        stage('Clonage') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/KhadijaOuf/TP-simulation-Jenkins.git' 
            }
        }

        // Étape 2 : Vérifier que Python et pip sont bien installés et accessibles sur le système
        stage('Vérification Python') {
            steps {
                // 'bat' permet d'exécuter une commande dans l'invite de commandes Windows (cmd)
                bat 'python --version'
                bat 'python -m pip --version'
            }
        }

        // Étape 3 : Installer les dépendances listées dans requirements.txt
        stage('Installation des dépendances') {
            steps {
                bat 'python -m pip install -r requirements.txt'
            }
        }

        // Étape 4 : Lancer les tests unitaires avec pytest
        stage('Tests unitaires') {
            steps {
                // Si un seul test échoue, pytest renvoie une erreur et arrête le build
                bat 'python -m pytest'
            }
        }
    }

    // Actions exécutées automatiquement après la fin des étapes
    post {
        // S'exécute dans tous les cas (succès ou échec)
        always {
            echo 'Pipeline terminé'
        }
        // S'exécute uniquement si toutes les étapes ont réussi
        success {
            echo 'BUILD SUCCESS'
        }
        // S'exécute uniquement si une étape ou un test a échoué
        failure {
            echo 'BUILD FAILED'
        }
    }
}