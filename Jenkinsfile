pipeline {
    agent any

    parameters {
        choice(name: 'ENV', choices: ['dev', 'prod'], description: 'Environment')
    }

    stages {
        stage('Deploy') {
            steps {
                echo "Deploying to ${params.ENV}"

                sshPublisher(publishers: [
                    sshPublisherDesc(
                        configName: 'remote-server',
                        transfers: [
                            sshTransfer(
                                sourceFiles: '**/*',
                                removePrefix: '',
                                remoteDirectory: '/home/ubuntu/deploy'
                            )
                        ]
                    )
                ])
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}