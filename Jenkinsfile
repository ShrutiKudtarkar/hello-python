pipeline {
    agent any

    environment {
        SONARQUBE = 'sonarqube'
        SCANNER = 'SonarScanner'
        SONAR_PROJECT_KEY = 'hello-python'
        SONAR_API_TOKEN = credentials('sonar-token')  // Jenkins secret
        SONAR_HOST_URL = 'http://34.93.29.136:9000'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/ShrutiKudtarkar/hello-python.git'
            }
        }

        stage('Install & Run Tests') {
            steps {
                sh '''
                  echo "Installing dependencies..."
                  python3 -m pip install --upgrade pip
                  pip3 install --user -r requirements.txt

                  echo "Running tests..."
                  python3 -m pytest -q
                '''
            }
        }

        stage('SonarQube Analysis (Async)') {
            steps {
                withSonarQubeEnv("${SONARQUBE}") {
                    withEnv(["PATH+SONAR=${tool SCANNER}/bin"]) {
                        sh '''
                          echo "Running SonarQube scan..."
                          sonar-scanner \
                            -Dsonar.projectKey=$SONAR_PROJECT_KEY \
                            -Dsonar.sources=. \
                            -Dsonar.host.url=$SONAR_HOST_URL \
                            -Dsonar.login=$SONAR_API_TOKEN \
                            -Dsonar.python.version=3.10
                        '''
                    }
                }
            }
        }

        stage('Deploy to App VM') {
            steps {
                sshagent(credentials: ['gce-ssh']) {
                    sh '''
                        echo "Deploying to App VM via SSH..."

                        ssh -o StrictHostKeyChecking=no shruti_clg1@35.244.3.101 "mkdir -p /home/shruti_clg1/app"
                        scp -o StrictHostKeyChecking=no -r * shruti_clg1@35.244.3.101:/home/shruti_clg1/app/

                        ssh -o StrictHostKeyChecking=no shruti_clg1@35.244.3.101 "
                          sudo systemctl daemon-reload &&
                          sudo systemctl restart flaskapp &&
                          sudo systemctl enable flaskapp
                        "

                        echo "Deployment complete."
                        echo "Test with: curl http://35.244.3.101:8080"
                    '''
                }
            }
        }

        stage('Optional: Check SonarQube Quality Gate') {
            steps {
                script {
                    echo "Checking SonarQube Quality Gate result..."
                    sh """
                      curl -s -u $SONAR_API_TOKEN: \
                        "$SONAR_HOST_URL/api/qualitygates/project_status?projectKey=$SONAR_PROJECT_KEY" \
                        | jq '.projectStatus.status'
                    """
                }
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline Succeeded"
        }
        failure {
            echo "❌ Pipeline Failed"
        }
    }
}

