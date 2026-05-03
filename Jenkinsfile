pipeline {
    agent any
    stages {
        stage('Build & Deploy') {
            steps {
                script {
                    sh "sed -i 's/BUILD_VERSION/${BUILD_NUMBER}/' index.html"
                    docker.build("myapp:${BUILD_NUMBER}")
                    sh 'docker stop running-app || true'
                    sh 'docker rm running-app || true'
                    sh "docker run -d -p 8002:80 --name running-app myapp:${BUILD_NUMBER}"
                }
            }
        }
    }
}