pipeline {
    agent any
    environment {
        SCANNER_HOME = tool 'SonarQube Scanner'
    }
    stages {
        stage('Build') {
            steps {
                sh 'docker build -t flask-app .'
            }
        }
        stage('Test') {
            steps {
                sh 'python3 -m py_compile app.py'
            }
        }
        stage('Analyze') {
            steps {
                sh "$SCANNER_HOME/bin/sonar-scanner -Dsonar.projectKey=flask-app -Dsonar.sources=. -Dsonar.host.url=http://sonarqube:9000 -Dsonar.login=PEGA_AQUI_TU_TOKEN_SQA"
                dependencyCheck additionalArguments: '--scan . --format HTML --format JSON --out reports', odcInstallation: 'Dependency-Check'
                dependencyCheckPublisher pattern: 'reports/dependency-check-report.xml'
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker rm -f flask-app || true'
                sh 'docker run -d --name flask-app -p 5050:5000 flask-app'
            }
        }
        stage('Security Test') {
            steps {
                sh 'mkdir -p reports && chmod 777 reports && sleep 5'
                sh 'docker run --rm --network host -v $(pwd)/reports:/zap/wrk/:rw ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://localhost:5050 -r zap-report.html || true'
            }
        }
    }
}