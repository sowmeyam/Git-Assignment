
pipeline {
    agent none

    options {
        timestamps()
    }

    stages {
        stage('Deploy to Test') {
            steps {
                script {
                    node('test') {

                        deleteDir()

                        checkout scm

                        env.TESTED_COMMIT = sh(
                            script: 'git rev-parse HEAD',
                            returnStdout: true
                        ).trim()

                        sh '''
                            mkdir -p /home/ansible/test-deploy

                            rsync -av --delete \
                            --exclude='.git' \
                            ./ /home/ansible/test-deploy/

                            echo "Files copied to TEST server"
                            ls -la /home/ansible/test-deploy
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'TEST deployment successful. Starting PROD job.'

            build job: 'prod',
                wait: false,
                parameters: [
                    string(
                        name: 'GIT_COMMIT',
                        value: env.TESTED_COMMIT
                    )
                ]
        }

        failure {
            echo 'TEST failed. PROD deployment will not start.'
        }
    }
}
