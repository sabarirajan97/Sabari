pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Build stage running'
}
}

stage('Test') {
    steps {
sh './app.sh'
}
}
stage('Deploy') {
steps {
echo 'Deploy stage completed'
}
}
}
}
