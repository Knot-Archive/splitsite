pipeline {
    agent any
    stages {
        stage('testing pipeline'){
              steps{
                    echo 'test1'
                    sh 'mkdir -p from-jenkins'
                    sh 'touch from-jenkins/test.txt'
              }
        }
        stage('ansible playbook'){
            steps {
                echo 'start deploy'
                withCredentials([string(credentialsId: 'splitsite-deploy-url', variable: 'DEPLOY_URL')]) {
                    sh '''
                        set +x
                        curl --fail --silent --output /dev/null "$DEPLOY_URL"
                    '''
                }
            }
        }
    }
}