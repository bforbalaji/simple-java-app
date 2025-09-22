pipeline {
    agent any
    
    stages {
        stage('Checkout Code') {
            steps {
                echo 'Checking out code from GitHub...'
                git branch: 'main', 
                    url: 'https://github.com/YOUR_USERNAME/simple-java-app.git'
            }
        }
        
        stage('Compile Java') {
            steps {
                echo 'Compiling Java program...'
                sh 'javac src/HelloWorld.java'
            }
        }
        
        stage('Execute Program') {
            steps {
                echo 'Running Java program...'
                sh 'cd src && java HelloWorld'
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline execution completed!'
        }
    }
}