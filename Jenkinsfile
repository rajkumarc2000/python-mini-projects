pipeline {
    // Run this pipeline on any available Jenkins agent
    agent any 
    // Define the sequence of actions
    stages {
        stage('Checkout') {
            steps {
                echo 'Pulling source code from repository...'
                checkout scm // Automatically pulls code from the linked SCM
            }
        }

        stage('Build') {
            steps {
                echo "Building application: ${env.APP_NAME}..."
                // Linux shell command (use 'bat' for Windows)
                sh '''
                  sudo apt-get update
                  sudo apt install -y python3 python3-venv python3-pip 
                  python3 Hello/hello.py
                '''
            }
        }

        
    }

    // Actions executed based on pipeline status
    post {
        always {
            echo 'Cleaning up workspace resources...'
        }
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Sending alert notification...'
        }
    }
}
