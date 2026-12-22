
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
                '''
            }
        }
    }

    post {
        success {
            echo 'ETL pipeline completed successfully!'
        }

        failure {
            echo 'ETL pipeline failed. Check console output.'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}
