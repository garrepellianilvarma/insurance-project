node {

    def tagName = "1.0"

    stage('Git Checkout') {
        echo "Checking out source code..."
        git branch: 'main', url: 'https://github.com/garrepellianilvarma/insurance-project.git'
    }

    stage('Build Application') {
        echo "Building Maven Project..."
        sh 'mvn clean package'
    }

    stage('Build Docker Image') {
        echo "Building Docker Image..."
        sh 'docker build -t anilvarma753/insure-me:1.0 .'
    }

    stage('Docker Login') {
        withCredentials([string(credentialsId: 'dock-password', variable: 'DOCKER_PASSWORD')]) {
            sh 'echo $DOCKER_PASSWORD | docker login -u anilvarma753 --password-stdin'
        }
    }

    stage('Push Docker Image') {
        sh 'docker push anilvarma753/insure-me:1.0'
    }

    stage('Deploy Container') {
        sh '''
        docker rm -f insure-me || true
        docker run -d --name insure-me -p 8081:8081 anilvarma753/insure-me:1.0
        '''
    }

    stage('Completed') {
        echo "Insurance Project Pipeline Completed Successfully"
    }
}
