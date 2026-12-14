
pipeline {
    agent any

    environment {
        APP_REPO = 'Somitraa/webhook-practice'
        EVALUATOR_REPO =
            'https://github.com/Somitraa/code-evaluator.git'
    }

    stages {

        stage('Check Pull Request') {
            steps {
                script {
                    if (!env.CHANGE_ID) {
                        error("This is not a Pull Request build")
                    }

                    echo "PR Number: ${env.CHANGE_ID}"
                    echo "Branch: ${env.CHANGE_BRANCH}"
                }
            }
        }

        stage('Checkout Application') {
            steps {
                checkout scm
            }
        }

        stage('Clone Evaluator Repository') {
            steps {
                bat '''
                    if exist evaluator rmdir /s /q evaluator

                    git clone %EVALUATOR_REPO% evaluator
                '''
            }
        }

        stage('Run Evaluation') {
            steps {
                bat '''
                    python evaluator\\evaluate.py ^
                    --source . ^
                    --output evaluation-report.json
                '''

                archiveArtifacts(
                    artifacts: 'evaluation-report.json',
                    fingerprint: true
                )
            }
        }

        stage('Check Score') {
            steps {
                script {
                    def report = new groovy.json.JsonSlurper()
                        .parseText(readFile('evaluation-report.json'))

                    def score = report.score as Integer

                    echo "Evaluation Score: ${score}/100"

                    if (score < 70) {
                        error("PR BLOCKED: Score below 70")
                    }

                    echo "Evaluation Passed"
                }
            }
        }

        stage('Approve Pull Request') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'github-pr-token',
                        variable: 'GH_TOKEN'
                    )
                ]) {
                    bat '''
                        gh pr review %CHANGE_ID% ^
                        --repo %APP_REPO% ^
                        --approve
                    '''
                }
            }
        }

        stage('Merge Pull Request') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'github-pr-token',
                        variable: 'GH_TOKEN'
                    )
                ]) {
                    bat '''
                        gh pr merge %CHANGE_ID% ^
                        --repo %APP_REPO% ^
                        --squash ^
                        --auto ^
                        --delete-branch
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "PR evaluation successful"
        }

        failure {
            echo "PR evaluation failed or merge was unsuccessful"
        }

        always {
            echo "Pipeline execution completed"
        }
    }
}
