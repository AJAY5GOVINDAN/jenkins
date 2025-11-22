pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Run Script') {
            steps {
                sh 'python3 hello.py'
            }
        }
    }

    post {
        always {
            echo "Pipeline run completed."
        }
    }
}
