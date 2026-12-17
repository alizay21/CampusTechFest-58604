
pipeline {
    agent any

    environment {
        DEPLOY_DIR = '/var/jenkins_home/techfest-deploy'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'GitHub checkout successful'
            }
        }

        stage('Verify') {
            steps {
                sh 'test -s index.html'
                echo 'index.html verified successfully'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    mkdir -p "$DEPLOY_DIR"
                    cp index.html "$DEPLOY_DIR/index.html"
                    echo "Deployment completed successfully"
                '''
            }
        }
    }
}
