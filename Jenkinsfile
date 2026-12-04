pipeline {
    agent any

    // Uncomment if Node.js is configured in Manage Jenkins -> Tools -> NodeJS:
    // tools {
    //     nodejs 'NodeJS-20'
    // }

    environment {
        REPO_URL  = 'https://github.com/sridhar447/car-decor.git'
        BRANCH    = 'main'
        APP_NAME  = 'car-decor-showroom-erp'
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    if (env.BRANCH_NAME) {
                        checkout scm
                    } else {
                        git branch: "${env.BRANCH}", url: "${env.REPO_URL}"
                    }
                }
            }
        }

        stage('Gitleaks Secret Scan') {
            steps {
                sh '''
                    set -e
                    if command -v gitleaks >/dev/null 2>&1; then
                        gitleaks git . \
                          --config .gitleaks.toml \
                          --report-format json \
                          --report-path gitleaks-report.json \
                          --redact \
                          --verbose \
                          --exit-code 1
                    else
                        docker run --rm -v "${WORKSPACE}:/repo" zricethezav/gitleaks:latest \
                          git /repo \
                          --config /repo/.gitleaks.toml \
                          --report-format json \
                          --report-path /repo/gitleaks-report.json \
                          --redact \
                          --verbose \
                          --exit-code 1
                    fi
                '''
            }
        }

        stage('Install & Build') {
            parallel {
                stage('Backend Check') {
                    steps {
                        dir('backend') {
                            sh '''
                                npm ci
                                node --check src/server.js
                            '''
                        }
                    }
                }
                stage('Frontend Build') {
                    steps {
                        dir('frontend') {
                            sh '''
                                npm ci
                                npm run build
                            '''
                        }
                    }
                }
            }
        }

        stage('SonarQube SAST') {
            steps {
                script {
                    def scannerCmd = 'sonar-scanner'
                    try {
                        def scannerHome = tool 'SonarScanner'
                        scannerCmd = "${scannerHome}/bin/sonar-scanner"
                    } catch (Exception ignored) {
                        // Falls back to PATH sonar-scanner or npx @sonar/scan
                    }

                    // 'SonarQube' must match Manage Jenkins -> System -> SonarQube servers
                    withSonarQubeEnv('SonarQube') {
                        sh """
                            set -e
                            if [ -x "${scannerCmd}" ] || command -v "${scannerCmd}" >/dev/null 2>&1; then
                                "${scannerCmd}" \
                                  -Dsonar.host.url="\${SONAR_HOST_URL}" \
                                  -Dsonar.token="\${SONAR_AUTH_TOKEN}"
                            else
                                npx --yes @sonar/scan \
                                  -Dsonar.host.url="\${SONAR_HOST_URL}" \
                                  -Dsonar.token="\${SONAR_AUTH_TOKEN}"
                            fi
                        """
                    }
                }
            }
        }

        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build') {
            when {
                expression { !env.BRANCH_NAME || env.BRANCH_NAME == 'main' }
            }
            steps {
                sh """
                    docker build -t ${APP_NAME}-backend:${IMAGE_TAG} -t ${APP_NAME}-backend:latest -f Dockerfile ./backend
                    docker build -t ${APP_NAME}-frontend:${IMAGE_TAG} -t ${APP_NAME}-frontend:latest -f frontend/Dockerfile ./frontend
                """
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'gitleaks-report.json', allowEmptyArchive: true
            cleanWs()
        }
        success {
            echo "Pipeline succeeded for ${APP_NAME} #${env.BUILD_NUMBER}"
        }
        failure {
            echo "Pipeline failed! Check Gitleaks report or SonarQube Quality Gate."
        }
    }
}
