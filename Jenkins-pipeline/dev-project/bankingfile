pipeline {
    agent any
    stages {
        stage("clone") {
            steps {
                git branch: 'branch1', url: 'https://github.com/viswkum/devops-125a.git'
            }
        }
        stage("rename") {
            steps {
                sh '''mv SBI SBI-NEWBANK
                mv hdfc HDFC-HEBBAL-BRANCH'''
            }
        }
    }
}
