pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        BRANCH = "${env.BRANCH_NAME ?: env.GIT_BRANCH?.replaceFirst(/^origin\\//, '') ?: 'unknown'}"
    }

    stages {
        stage('Checkout info') {
            steps {
                echo "Building branch: ${BRANCH}"
                echo "Commit: ${env.GIT_COMMIT ?: 'local'}"
            }
        }

        stage('Build') {
            steps {
                echo "Compile/build for ${BRANCH}"
                sh 'echo build-ok'
            }
        }

        stage('Test') {
            steps {
                echo "Run tests for ${BRANCH}"
                sh 'echo test-ok'
            }
        }

        stage('Develop integration') {
            when {
                branch 'develop'
            }
            steps {
                echo 'develop: integration checks and staging deploy'
                sh 'echo develop-deploy-ok'
            }
        }

        stage('Release') {
            when {
                branch 'main'
            }
            steps {
                echo 'main: release and production deploy'
                sh 'echo main-release-ok'
            }
        }

        stage('Feature preview') {
            when {
                allOf {
                    not { branch 'main' }
                    not { branch 'develop' }
                }
            }
            steps {
                echo "feature branch ${BRANCH}: lint and preview only, no deploy"
                sh 'echo feature-preview-ok'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded on ${BRANCH}"
        }
        failure {
            echo "Pipeline failed on ${BRANCH}"
        }
    }
}
