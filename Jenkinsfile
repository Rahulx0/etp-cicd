pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Build ${env.BRANCH_NAME}"
            }
        }

        stage('Main steps') {
            when { branch 'main' }
            steps {
                echo 'Run release checks and production deployment'
            }
        }

        stage('Develop steps') {
            when { branch 'develop' }
            steps {
                echo 'Run integration checks and staging deployment'
            }
        }

        stage('Feature steps') {
            when {
                allOf {
                    not { branch 'main' }
                    not { branch 'develop' }
                }
            }
            steps {
                echo "Run feature checks for ${env.BRANCH_NAME}"
            }
        }
    }
}
