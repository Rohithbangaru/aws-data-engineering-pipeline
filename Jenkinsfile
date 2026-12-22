
pipeline {
    agent any

    environment {
        PYTHONUNBUFFERED = '1'
    }

    stages {

        stage('Install Dependencies') {
            steps {
                echo 'Installing Python dependencies'

                sh '''
                    python3 -m venv .venv
                    .venv/bin/python -m pip install -r requirements.txt
                '''
            }
        }

        stage('Run ETL Scripts') {
            steps {
                echo 'Executing ETL scripts'

                sh '''
                    .venv/bin/python jenkins_main.py

                    # Add your actual ETL scripts below:
                    # .venv/bin/python scripts/initialize_database.py
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('sonarqube-local') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'ETL pipeline and SonarQube analysis completed!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}
