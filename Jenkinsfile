pipeline {
    agent any
    environment {
        SONAR_HOST_URL = 'http://sonarqube:9000'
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
                withSonarQubeEnv('SonarQube') {
                    sh 'sonar-scanner -Dsonar.projectKey=flask-app -Dsonar.sources=.'
                }
            }
        }
        stage('Deploy') {
            steps {
                echo 'Desplegando app en puerto 5050...'
                sh 'docker rm -f flask-app-test || true'
                sh 'docker run -d --name flask-app-test -p 5050:5000 flask-app'
            }
        }
        stage('Security Test') {
            steps {
                echo 'Ejecutando OWASP Dependency-Check (v12.x.x)...'
                dependencyCheck additionalArguments: '--scan ./ --format HTML --format XML', odcInstallation: 'Dependency-Check'
                dependencyCheckPublisher pattern: 'dependency-check-report.xml'
                
                echo 'Ejecutando OWASP ZAP...'
                sh 'docker run --rm --network="host" -v $(pwd):/zap/wrk/:rw ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://localhost:5050/hello?name=TEST -r zap-report.html || true'
            }
        }
    }
}
