pipeline{
    agent any

    tools {
        jdk 'java-11'
        maven 'maven'

    }

    stages{
        stage('Git-Checkout'){
            steps{
                git branch : 'test', url: 'https://github.com/KavyaAbhi18/Web-Application-Java.git'

            }
        }
        stage('code compile'){
            steps{
                sh 'mvn compile'
            }
        }
        stage("code packing"){
            steps{
                sh 'mvn clean install'
            }
        }
        stage('Build image'){
            steps{
                sh 'docker build -t kavyashree18/project1 .'
            }

        }
        stage('container details'){
            steps{
                sh '''
		docker rm -f c5 || true                
		docker run -it -d --name c5 -p 9001:8080 kavyashree18/project1
                '''
            }
        }

         stage('Login to Docker Hub') {
                    steps {
                        script {
                            withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                                sh "echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin"
                            }
                        }
                    }
        }

        stage('Pushing image to repository'){
            steps{
                sh 'docker push kavyashree18/project1'
            }
        }
    }
}
