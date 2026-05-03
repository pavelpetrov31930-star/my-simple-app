pipeline {
    agent any
    stages {
        stage('Build & Deploy') {
            steps {
                script {
                    // Включаем UTF-8 локаль, чтобы sed не ломал русские буквы
                    sh '''
                        export LC_ALL=C.UTF-8
                        sed -i "s/BUILD_VERSION/${BUILD_NUMBER}/" index.html
                    '''
                    docker.build("myapp:${BUILD_NUMBER}")
                    sh 'docker stop running-app || true'
                    sh 'docker rm running-app || true'
                    sh "docker run -d -p 8002:80 --name running-app myapp:${BUILD_NUMBER}"
                }
            }
        }
    }
}