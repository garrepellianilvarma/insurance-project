node {

    def dockerCMD = "docker"
    def mavenCMD = "mvn"
    def tagName = "1.0"

    stage('Git Checkout') {
        echo "Checking out source code..."
        git branch: 'main', url: 'https://github.com/garrepellianilvarma/insurance-project.git'
    }

    stage('Build Application') {
        echo "Building Maven Project..."
        sh "${mavenCMD} clean package"
    }

    stage('Build Docker Image') {
        echo "Building Docker Image..."
        sh "${dockerCMD} build -t YOUR_DOCKERHUB_USERNAME/insure-me:${tagName} ."
    }

    stage('Docker Login') {
        withCredentials([string(credentialsId: 'dock-password', variable: 'DOCKER_PASSWORD')]) {
            sh "${dockerCMD} login -u YOUR_DOCKERHUB_USERNAME -p ${DOCKER_PASSWORD}"
        }
    }

    stage('Push Docker Image') {
        sh "${dockerCMD} push YOUR_DOCKERHUB_USERNAME/insure-me:${tagName}"
    }

    stage('Deploy Container') {
        sh """
        ${dockerCMD} rm -f insure-me || true
        ${dockerCMD} run -d --name insure-me -p 8081:8081 YOUR_DOCKERHUB_USERNAME/insure-me:${tagName}
        """
    }

    stage('Finished') {
        echo "Insurance Project Pipeline Completed Successfully."
    }
}
