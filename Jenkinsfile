pipeline {
    agent any
    options {
        timestamps()
        disableConcurrentBuilds()
    }
    triggers {
        githubPush()
    }
    environment {
        STUDENT_ID = 'FA23-BDS-064'
        SENDER     = 'naqiyaali123@gmail.com'
        TESTS_REPO = 'https://github.com/naqiya05/devops-assignment3-tests.git'
        APP_URL    = 'http://localhost:8081'
    }
    stages {
        stage('Deploy Application') {
            steps {
                sh 'docker compose up -d --build'
            }
        }
        stage('Wait for Application') {
            steps {
                sh '''
                    for i in $(seq 1 40); do
                        code=$(curl -s -o /dev/null -w "%{http_code}" $APP_URL/ || true)
                        if [ "$code" = "200" ]; then
                            echo "Application is up"
                            exit 0
                        fi
                        sleep 3
                    done
                    echo "Application did not become ready"
                    exit 1
                '''
            }
        }
        stage('Fetch Test Code') {
            steps {
                dir('tests') {
                    git url: env.TESTS_REPO, branch: 'main'
                }
            }
        }
        stage('Run Selenium Tests') {
            steps {
                sh '''
                    docker build -q -t selenium-tests tests
                    rm -rf results && mkdir results
                    docker run --rm --network host --user $(id -u):$(id -g) -e HOME=/tmp \
                        -e APP_URL=$APP_URL -v "$PWD/results:/tests/results" \
                        selenium-tests > results/output.txt 2>&1 || rc=$?
                    cat results/output.txt
                    exit ${rc:-0}
                '''
            }
        }
    }
    post {
        always {
            junit allowEmptyResults: true, testResults: 'results/junit.xml'
            script {
                def author  = sh(script: 'git log -1 --pretty=format:%ae', returnStdout: true).trim()
                def name    = sh(script: 'git log -1 --pretty=format:%an', returnStdout: true).trim()
                def summary = fileExists('results/output.txt') ? sh(script: 'tail -n 30 results/output.txt', returnStdout: true) : 'No test output was produced.'
                try {
                    mail to: author,
                         from: env.SENDER,
                         subject: "[${env.STUDENT_ID}] Selenium tests, build #${env.BUILD_NUMBER}: ${currentBuild.currentResult}",
                         body: "Hello ${name},\n\nYour push triggered build #${env.BUILD_NUMBER}.\nResult: ${currentBuild.currentResult}\nBuild page: ${env.BUILD_URL}\n\nLast lines of the test output:\n\n${summary}\n"
                } catch (err) {
                    echo "Email failed: ${err}"
                }
            }
        }
    }
}
