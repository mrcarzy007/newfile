pipeline {
    agent any 
    
    environment{
        DOCKER_HUB =  "devopsaditya123"
        DOCKER_IMAGE = "${DOCKER_HUB}/filenew"
        DOCKER_TAG = "v1"
    }

    stages {
        stage("Git Checkout"){
            steps{
                git branch: 'main',
                url: "https://github.com/mrcarzy007/newfile.git"
            }
        }
        stage("docker Build Image"){
          steps{
            echo  "docker Build"
            sh "docker build -t ${env.DOCKER_IMAGE}:${env.DOCKER_TAG} ."

          }  
        }
        stage("docker Hub Login"){
          steps{
            withCredentials([usernamePassword(credentialsId: "docker-cred", usernameVariable: "USER", passwordVariable: "PASS")]){
               sh "echo $PASS | docker login -u $USER --password-stdin"
               sh "docker push ${env.DOCKER_IMAGE}:${env.DOCKER_TAG}" 
            }
          }
        }
    }
}