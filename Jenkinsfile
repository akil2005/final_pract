pipeline{
    agent any

    stages{
        stage('git_log'){
            steps{
                git 'https://github.com/akil2005/final_pract'
            }
        }
        stage('image_pull'){
            steps{
                bat '''
                    docker pull akilesh05/img1:v1
                 '''
            }
        }
        stage('creating_container'){
            steps{
                
                bat 'docker run -d akilesh05/img1:v1'
            }
        }
    }
}