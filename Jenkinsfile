pipeline {
    agent any
    tools {
        maven 'Maven' // Must match the name in Jenkins Global Tool Configuration [cite: 299, 329]
    }
    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/hrishikeshnerkar956/maven-jenkins-demo.git' // Replace with your actual URL [cite: 303, 323]
            }
        }
        stage('Build') {
            steps {
                bat 'mvn clean compile' // Compiles the code [cite: 308]
            }
        }
        stage('Test') {
            steps {
                bat 'mvn test' // Runs unit tests [cite: 313]
            }
        }
        stage('Package') {
            steps {
                bat 'mvn package' // Creates the JAR file [cite: 318]
            }
        }
    }
}