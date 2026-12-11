pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/SaaimAliKhaan/nodejs-demo-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t nodejs-demo-app:latest .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh 'docker rm -f nodejs-test || true'
                sh 'docker run -d --name nodejs-test -p 5000:5000 nodejs-demo-app:latest'
            }
        }
    }
}
