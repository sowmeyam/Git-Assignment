pipeline {
    agent any

    stages {
        stage('Pull Git Content') {
            steps {
                dir('GitContent') {
                    git branch: 'develop',
                        url: 'https://github.com/sowmeyam/Git-Assignment.git'
                }
            }
        }

        stage('Verify Downloaded Files') {
            steps {
                echo 'Git content downloaded successfully'
                sh 'ls -la GitContent'
            }
        }
    }
}
