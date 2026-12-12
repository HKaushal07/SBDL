pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                bat 'pipenv sync'
            }
        }

        stage('Test') {
            steps {
                bat 'pipenv run pytest'
            }
        }

        stage('Package') {
            when {
                anyOf {
                    branch "master"
                    branch "release"
                }
            }
            steps {
                bat 'powershell Compress-Archive -Path lib -DestinationPath sbdl.zip -Force'
            }
        }

        stage('Release') {
            when {
                branch 'release'
            }
            steps {
                bat 'echo Release deployment skipped'
            }
        }

        stage('Deploy') {
            when {
                branch 'master'
            }
            steps {
                bat 'echo Master Deployment skipped'
            }
        }
    }
}