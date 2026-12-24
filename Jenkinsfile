pipeline {
    agent {
        label 'linux-agent'
    }

    stages {
        stage('Check Linux Agent') {
            steps {
                echo 'Jenkins Linux agent connected successfully!'

                sh 'whoami'
                sh 'java -version'
                sh 'pwd'
            }
        }

        stage('Build Success') {
            steps {
                echo 'Jenkins Remoting Task Completed Successfully!'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
    }
}
