pipeline {
    agent any

    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/pravinkumar-j/carweb-static-test.git'
            }
        }

        stage('Deploy Website') {
            steps {
                sh 'sudo cp -r * /var/www/html/'
            }
        }
    }
}
