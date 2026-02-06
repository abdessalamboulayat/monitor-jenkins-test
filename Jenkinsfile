pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        REPO_BRANCH = "${env.BRANCH_NAME}"
        GIT_COMMIT_SHORT = "${env.GIT_COMMIT?.take(7)}"
    }

    parameters {
        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run test stage'
        )
        choice(
            name: 'DEPLOY_ENV',
            choices: ['dev', 'staging', 'prod'],
            description: 'Deployment environment'
        )
    }

    stages {

        stage('Info') {
            steps {
                echo "Branch: ${REPO_BRANCH}"
                echo "Commit: ${GIT_COMMIT_SHORT}"
                echo "Job: ${env.JOB_NAME}"
            }
        }

        stage('Build') {
            steps {
                echo "Building on branch ${REPO_BRANCH}"
            }
        }

        stage('Test') {
            when {
                expression { params.RUN_TESTS }
            }
            steps {
                echo "Running tests on ${REPO_BRANCH}"
                sh 'scripts/echo-env.sh'
            }
        }

        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                echo "Deploying to ${params.DEPLOY_ENV}"
            }
        }
    }

    post {
        success {
            echo "Pipeline SUCCESS on ${REPO_BRANCH}"
        }
        failure {
            echo "Pipeline FAILURE on ${REPO_BRANCH}"
        }
        always {
            echo "Pipeline finished"
        }
    }
}
