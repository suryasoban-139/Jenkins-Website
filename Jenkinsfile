pipeline {

    agent any

    environment {
        SERVER_IP = '10.0.17.186'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Code downloaded from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building website'

                sh 'test -f index.html'
                sh 'test -f style.css'

                echo 'Build successful'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing website'

                sh 'grep -q "DevOps Project" index.html'

                echo 'Testing successful'
            }
        }

        stage('Deploy') {
            steps {
                sshagent(credentials: ['website-server-ssh']) {

                    sh """
                        ssh ubuntu@${10.0.18.177} \
                        'mkdir -p /var/www/html'

                        scp index.html style.css \
                        ubuntu@${10.0.18.177}:/var/www/html/

                        ssh ubuntu@${10.0.18.177} \
                        'chmod 644 /var/www/html/index.html /var/www/html/style.css'
                    """
                }
            }
        }
    }

    post {
        success {
            echo 'Website deployed successfully!'
        }

        failure {
            echo 'Deployment failed!'
        }
    }
}
