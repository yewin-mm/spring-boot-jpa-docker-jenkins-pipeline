pipeline {
    agent any

    tools {
        maven 'M2_HOME'
        jdk 'JAVA_HOME'
    }

    environment {
        SONAR_TOKEN = credentials('sonar-token')
    }

    stages {
        stage('Clean Workspace') {
            steps {
                deleteDir()
            }
        }

        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/oktadev/spring-boot-docker-example.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile -DskipTests'
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'mvn test -Dtest=*Test'
            }
        }

        stage('SAST - SonarQube') {
            steps {
                sh "mvn sonar:sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.login=${SONAR_TOKEN}"
            }
        }

        stage('SCA - Dependency Check') {
            steps {
                sh 'mvn org.owasp:dependency-check-maven:check'
            }
        }

        stage('Docker Security Scan') {
            steps {
                sh '''
                    # Build l'image Docker
                    docker build -t springboot-app:latest .
                    # Scan de sécurité avec Trivy
                    trivy image springboot-app:latest
                '''
            }
        }

        stage('Gitleaks Scan') {
            steps {
                sh '''
                    docker run --rm -v $WORKSPACE:/src zricethezav/gitleaks:latest detect --source /src --exit-code 0
                '''
            }
        }

        stage('Security Gate') {
            steps {
                script {
                    // Vérification qualité SonarQube
                    def qualityGate = waitForQualityGate()
                    if (qualityGate.status != 'OK') {
                        error "❌ SonarQube Quality Gate failed - Pipeline blocked"
                    }
                    echo "✅ SonarQube Quality Gate passed"
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    # Arrête l'instance précédente si elle existe
                    pkill -f "demo-0.0.1-SNAPSHOT.jar" || true
                    # Démarre sur le port 8081 pour éviter conflit avec Jenkins
                    nohup java -jar target/demo-0.0.1-SNAPSHOT.jar --server.port=8081 > app.log 2>&1 &
                    sleep 10
                    echo "🚀 Application Spring Boot déployée avec succès"
                    echo "🌐 Disponible sur: http://192.168.33.10:8081"
                    echo "📱 Testez: http://192.168.33.10:8081/hello"
                '''
            }
        }

        stage('DAST - Web Scan') {
            steps {
                script {
                    sh '''
                        mkdir -p zap-reports
                        chmod 777 zap-reports
                        # Scan de VOTRE app déployée sur le port 8081
                        docker run --rm -t \
                        -v $(pwd)/zap-reports:/zap/wrk \
                        ghcr.io/zaproxy/zaproxy:stable \
                        zap-baseline.py -t http://192.168.33.10:8081 \
                        -r zap_report.html -J zap_out.json -I -d
                    '''
                }
            }
        }
    }

    post {
        always {
            // Archivage des rapports de sécurité
            archiveArtifacts artifacts: '**/zap-reports/*.html, **/target/dependency-check-report.html, app.log', fingerprint: true
            echo '🔚 Pipeline DevSecOps terminé !'
        }
        success {
            emailext(
                to: "mnakhli560@gmail.com",
                subject: "✅ Pipeline DevSecOps réussi : ${currentBuild.fullDisplayName}",
                body: """
                La pipeline DevSecOps a réussi avec succès !
                
                📊 Rapports générés :
                - SAST (SonarQube) : http://localhost:9000
                - SCA (Dependency Check) : Voir pièces jointes
                - DAST (ZAP) : Voir pièces jointes
                
                🌐 Application déployée : http://192.168.33.10:8081
                
                Consultez les logs complets : ${env.BUILD_URL}
                """
            )
            echo "📧 Email de notification envoyé"
        }
        failure {
            emailext(
                to: "mnakhli560@gmail.com",
                subject: "❌ Pipeline DevSecOps échoué : ${currentBuild.fullDisplayName}",
                body: """
                Attention : La pipeline DevSecOps a échoué !
                
                🔍 Causes possibles :
                - Échec des tests de sécurité
                - Vulnérabilités critiques détectées
                - Problèmes de qualité de code
                
                Consultez les logs détaillés : ${env.BUILD_URL}
                
                Action requise : Analyse et correction des vulnérabilités.
                """
            )
        }
    }
}
