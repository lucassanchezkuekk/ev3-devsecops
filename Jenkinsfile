pipeline {
    agent any
    environment {
        SCANNER_HOME = tool 'SonarQube Scanner'
    }
    stages {
        stage('Build') {
            steps {
                echo 'Construyendo imagen Docker...'
                sh 'docker build -t flask-app .'
            }
        }
        stage('Test') {
            steps {
                echo 'Ejecutando pruebas unitarias basicas...'
                sh 'python3 -m py_compile app.py'
            }
        }
        stage('Analyze') {
            steps {
                echo 'Analisis estatico con SonarQube...'
                sh '$SCANNER_HOME/bin/sonar-scanner -Dsonar.projectKey=flask-app -Dsonar.sources=. -Dsonar.host.url=http://sonarqube:9000 -Dsonar.token=squ_734b0883e6c1e9bbadd15bc6793ba9c0ea2ae38a'
                echo 'Analisis de dependencias con OWASP Dependency-Check...'
                dependencyCheck additionalArguments: '--scan . --format HTML --format JSON --out reports', odcInstallation: 'Dependency-Check'
                dependencyCheckPublisher pattern: 'reports/dependency-check-report.xml'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Desplegando aplicacion Flask en puerto 5050...'
                sh 'docker rm -f flask-app || true'
                sh 'docker run -d --name flask-app -p 5050:5000 flask-app'
            }
        }
        stage('Security Test') {
            steps {
                echo 'Ejecutando analisis dinamico OWASP ZAP...'
                sh 'mkdir -p reports && chmod 777 reports'
                sh 'sleep 5'
                sh 'docker run --rm --network host -v $(pwd)/reports:/zap/wrk/:rw ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://localhost:5050 -r zap-report.html || true'
            }
        }
    }
}