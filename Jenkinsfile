pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Building ${env.BRANCH_NAME}"
            }
        }

        stage('Test') {
            steps {
                echo 'Tests passed'
            }
        }

        stage('Branch-specific work') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        echo 'Release from main'
                    } else if (env.BRANCH_NAME == 'develop') {
                        echo 'Deploy to staging from develop'
                    } else {
                        echo "Feature branch ${env.BRANCH_NAME}: preview only"
                    }
                }
            }
        }
    }
}
