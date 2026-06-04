pipeline{
    agent any

    stages{
        stage('git_log'){
            steps{
                bat 'git log --oneline'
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