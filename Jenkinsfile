pipeline {
    agent any
    
    environment {
        DOCKER_IMAGE = "ramkumar1999/my-nodejs:${env.BUILD_NUMBER}"
    }
    
    tools {
        nodejs 'nodejs'
    }

    stages {
        stage('clean workspace') {
            steps {
                cleanWs()
            }
        }
        stage('Git checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Ramkumar120/main-task.git'
            }
        }
        stage('Install dependencies') {
            steps {
                sh "npm install"
            }
        }
        stage('Build Docker Image') {
            steps {
                script{
                   withCredentials([usernamePassword(credentialsId: 'docker-token', passwordVariable: 'password', usernameVariable: 'username')])  {
                        sh '''
                            echo "$password" | docker login -u ${username} --password-stdin
                            docker build -t ${DOCKER_IMAGE} .
                            docker push ${DOCKER_IMAGE} 
                        '''
                    }
                }
            }
        }
         stage('Trivy scan') {
            steps {
                sh "trivy image ${DOCKER_IMAGE}"
            }
        }
        stage('Docker image Deployment') {
            steps {
                sh ''' 
                    docker stop nodejs-app || true
                    docker rm nodejs-app || true
                    docker run -d -p 5006:5006 --name nodejs-app ${DOCKR_IMAGE}                
                '''
            }
        }
    }
}    
