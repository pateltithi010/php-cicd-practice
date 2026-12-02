pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Downloading PHP code from GitHub'
                git branch: 'main',
                    url: 'https://github.com/pateltithi010/php-cicd-practice.git'
            }
        }

        stage('Test') {
            steps {
                echo 'Checking PHP syntax'
                sh 'php -l index.php'
                echo 'PHP Test Passed!'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying PHP website to Apache'
                sh 'install -m 644 index.php /var/www/html/index.php'
                echo 'Deployment Successful!'
            }
        }
    }

    post {
        success {
            echo 'PHP CI/CD Pipeline Completed Successfully!'
        }
        failure {
            echo 'PHP CI/CD Pipeline Failed!'
        }
    }
}
