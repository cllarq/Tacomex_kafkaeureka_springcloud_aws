pipeline {
    agent any

    stages {
        stage('1. Verificar Herramientas') {
            steps {
                echo 'Iniciando pipeline de Tacomex...'
                sh 'java -version'
            }
        }

        stage('2. Compilar Order Service') {
            steps {
                dir('order-service') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean compile'
                }
            }
        }

        stage('3. Ejecutar Pruebas') {
            steps {
                dir('order-service') {
                    sh './mvnw test'
                }
            }
        }

        stage('4. Análisis de Calidad (SonarQube)') {
            steps {
                dir('order-service') {
                    withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                        sh '''
                            ./mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                              -Dsonar.projectKey=tacomex-order-service \
                              -Dsonar.projectName='tacomex-order-service' \
                              -Dsonar.host.url=http://host.docker.internal:9000 \
                              -Dsonar.token=$SONAR_TOKEN
                        '''
                    }
                }
            }
        }

        stage('5. Empaquetar JAR (Entrega Continua)') {
            steps {
                echo 'Generando archivo .jar de producción...'
                dir('order-service') {
                    sh './mvnw package -DskipTests'
                }
                // Guarda el .jar generado en Jenkins para descargarlo o desplegarlo
                archiveArtifacts artifacts: 'order-service/target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo '¡ÉXITO! Pipeline completo: compilado, probado y .jar guardado.'
        }
        failure {
            echo 'ERROR: El pipeline falló. Revisa los logs.'
        }
    }
}
